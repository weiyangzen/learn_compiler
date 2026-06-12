# Research: sources/linux/net/smc/Kconfig

## Purpose
This Kconfig file defines build-time configuration options for the SMC socket protocol family, its diagnostic interface, and an optional eBPF hook for SMC handshake control.

## Important APIs/Data Structures
The symbols are `CONFIG_SMC`, `CONFIG_SMC_DIAG`, and `CONFIG_SMC_HS_CTRL_BPF`. `SMC` is a tristate depending on `INET`, `INFINIBAND`, and `DIBS`. `SMC_DIAG` is a tristate depending on `SMC`. `SMC_HS_CTRL_BPF` is a bool depending on `SMC`, `BPF_JIT`, and `BPF_SYSCALL`, defaulting to `y`.

## Control Flow
Kconfig presents the SMC protocol option first. If enabled, the diagnostic and handshake BPF controls become available subject to their dependencies. The selected symbols then control object inclusion in `net/smc/Makefile`.

## Dependencies
The base protocol requires IP networking, InfiniBand/RDMA support, and DIBS. The BPF handshake hook requires JIT and syscall BPF support. Diagnostic support requires the main SMC protocol.

## Integration Points
`CONFIG_SMC` gates the main `smc.o` composite object. `CONFIG_SMC_DIAG` gates `smc_diag.o`. `CONFIG_SMC_HS_CTRL_BPF` adds `smc_hs_bpf.o` to the main SMC object through the Makefile.

## Risks
The BPF option defaults to enabled when dependencies are satisfied, increasing compiled feature surface for SMC builds. Help text contains a spelling issue ("filtring") but no functional effect. Dependency changes here directly affect whether SMC code is visible to builds and tests.

## Test/Build Signals
Configuration tests should cover SMC as built-in, module, and disabled; SMC_DIAG as module/built-in with SMC; and BPF hook inclusion only when all BPF dependencies are present.
