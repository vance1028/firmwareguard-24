# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

tenant-a 的发布主管 token 被拿到 tenant-b 请求中，角色名相同就通过鉴权并读取了对方活动。此次只定位问题，不要改动仓库代码；请保留跨租户认证结果，检查会话身份与请求租户在调用链中的比对，并提交对应源码证据。认证测试、生产实现和配置保持原样。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-24
- 仓库地址：https://github.com/vance1028/firmwareguard-24.git
- parent SHA：83f9c4760ec92936693f16923d7c2676159d3624

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-24.git bug-repro
cd bug-repro
git checkout --detach 83f9c4760ec92936693f16923d7c2676159d3624
go test ./internal/service -run ^TestSessionCannotCrossTenant$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestSessionCannotCrossTenant$ -count=1
--- FAIL: TestSessionCannotCrossTenant (0.00s)
    firmware_control_contract_test.go:336: authentication err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.002s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestSessionCannotCrossTenant$ -count=1
--- FAIL: TestSessionCannotCrossTenant (0.01s)
    firmware_control_contract_test.go:336: authentication err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.281s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

结论必须说明触发条件、具体符号中的错误行为，以及它如何造成可观察异常。诊断结论需明确命中具体 Go 文件与符号，并用实际运行现象、相关源码路径和定向复现串起错误动作到可观察症状的完整因果链；TestSessionCannotCrossTenant 的失败只能作为复现证据，不能代替根因说明。调查期间保持目标仓库代码、测试和配置零改动。
