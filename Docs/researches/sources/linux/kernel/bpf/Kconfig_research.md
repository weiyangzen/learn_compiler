# Research: sources/linux/kernel/bpf/Kconfig

## Purpose
This Kconfig fragment defines core BPF feature switches: the base BPF interpreter dependency symbol, architecture JIT capability flags, BPF syscall support, JIT policy, unprivileged defaults, preload inclusion, and BPF LSM support.

## Important APIs/Data Structures
- `config BPF`: base boolean selected by BPF users and selecting `CRYPTO_LIB_SHA256`.
- `config HAVE_CBPF_JIT`, `HAVE_EBPF_JIT`, and `ARCH_WANT_DEFAULT_BPF_JIT`: architecture capability/preference flags.
- `config BPF_SYSCALL`: enables the `bpf()` syscall and selects supporting kernel infrastructure.
- `config BPF_JIT`, `BPF_JIT_ALWAYS_ON`, and `BPF_JIT_DEFAULT_ON`: control JIT availability and default state.
- `config BPF_UNPRIV_DEFAULT_OFF`: sets default unprivileged BPF policy.
- `source "kernel/bpf/preload/Kconfig"` includes preload options.
- `config BPF_LSM`: enables BPF LSM instrumentation.

## Control Flow
Kconfig evaluates architecture-provided capability symbols first, then presents the "BPF subsystem" menu. Selecting `BPF_SYSCALL` pulls in base BPF and RCU/printf/network dependencies. JIT options depend on base BPF and architecture JIT capability. BPF LSM is only visible when BPF events, syscall, security, and JIT support are present.

## Dependencies
- Architecture Kconfig must select `HAVE_CBPF_JIT` or `HAVE_EBPF_JIT`.
- `BPF_SYSCALL` selects `IRQ_WORK`, `NEED_TASKS_RCU`, `TASKS_TRACE_RCU`, `BINARY_PRINTF`, and network helpers when `NET=y`.
- `BPF_JIT` selects `EXECMEM`.
- `BPF_LSM` depends on `BPF_EVENTS`, `BPF_SYSCALL`, `SECURITY`, and `BPF_JIT`.

## Integration Points
- Drives object inclusion in `kernel/bpf/Makefile`.
- Exposes user-visible BPF options in kernel configuration tools.
- Sets default behavior for `/proc/sys/kernel/unprivileged_bpf_disabled` and JIT sysctls via downstream code.

## Risks
- Dependency mistakes can expose build combinations where source files are compiled without required subsystem APIs.
- `BPF_JIT_ALWAYS_ON` intentionally removes interpreter fallback and changes security/performance behavior.
- BPF LSM requires JIT and security infrastructure; enabling it in partial configs would break builds.

## Test/Build Signals
- Kconfig validation should cover minimal `BPF=n`, `BPF_SYSCALL=y`, JIT-capable arch, non-JIT arch, and `BPF_LSM=y`.
- The matching Makefile should include or exclude BPF objects consistently with these symbols.
