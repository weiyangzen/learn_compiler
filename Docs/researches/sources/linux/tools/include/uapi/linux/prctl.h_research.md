# Research: sources/linux/tools/include/uapi/linux/prctl.h

## Purpose
This header enumerates the process-control operations accepted by `prctl(2)`, covering process metadata, security state, architecture features, memory-management controls, speculation controls, and newer platform-specific execution controls.

## Important APIs/Data Structures
The file is mostly `PR_*` operation constants and argument values. Notable groups include death signals, dumpability, unaligned/FPU behavior, process name, seccomp, capability bounding and ambient sets, `no_new_privs`, transparent hugepage disable, SVE/SME vector length, speculation controls, pointer authentication, tagged addresses/MTE, syscall user dispatch, core scheduling, MDWE, RISC-V vector/icache controls, PowerPC DEXCR controls, shadow stack controls, timer restore IDs, and futex hash management. `struct prctl_mm_map` describes the extended `PR_SET_MM_MAP` payload.

## Control Flow
There is no local implementation. Runtime flow is a direct `prctl(option, arg2, arg3, arg4, arg5)` call; the meaning and validation of later arguments depend entirely on the first `PR_*` operation.

## Dependencies
It depends on `<linux/types.h>` for `__u*` fields in `struct prctl_mm_map`. Several operations also depend at runtime on architecture support, kernel config, capabilities, and LSM policy.

## Integration Points
It is used by process launchers, sandboxes, CRIU, language runtimes, security wrappers, architecture test tools, and libc-exposed `prctl` callers. It also connects to seccomp definitions in `seccomp.h`.

## Risks
The syscall is multiplexed and weakly typed, so userspace can easily pass incorrectly sized pointers or architecture-inappropriate values. Constants are ABI-reserved even when features are removed, so renumbering or reuse would be unsafe.

## Test/Build Signals
Build signals are header compilation and syscall wrapper compatibility. Runtime tests should probe return values and `errno` for supported and unsupported options, including permission-sensitive operations such as `PR_SET_MM` and architecture-specific controls.
