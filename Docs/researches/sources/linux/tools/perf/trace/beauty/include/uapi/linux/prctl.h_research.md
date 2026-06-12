# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/prctl.h

## Purpose

`prctl.h` defines the numeric command and option ABI for `prctl(2)`, covering process attributes, privilege controls, architecture controls, memory map tuning, speculation controls, scheduler/core sharing, shadow stacks, restore-oriented controls, futex hashing, rseq slice extension, and control-flow integrity settings.

## Important APIs and Data Structures

- Core commands include parent-death signal, dumpability, unaligned/FPU controls, keepcaps, timing, process name, endian mode, seccomp, capability bounding/ambient sets, TSC control, securebits, timer slack, perf event enable/disable, and machine-check kill policy.
- `PR_SET_MM` subcommands and `struct prctl_mm_map` support checkpoint/restore-style updates to selected memory descriptor fields and `/proc` reporting.
- Security and privilege controls include `PR_SET_PTRACER`, `PR_SET_NO_NEW_PRIVS`, `PR_SET_MDWE`, memory merge controls, and CFI controls.
- Architecture-specific controls cover SVE/SME vector length, pointer authentication, tagged addresses/MTE/PMLEN, RISC-V vector and icache controls, PowerPC DEXCR, and shadow stack state.
- Scheduler/runtime controls include syscall user dispatch, scheduler core sharing, IO flusher status, timer restore IDs, futex hash slots, and rseq slice extension.
- `PR_*` option constants define nested command values, return states, masks, and lock/enable/disable bits.

## Control Flow

Userspace calls `prctl(option, arg2, arg3, arg4, arg5)`. The first argument selects a command family, and later arguments are interpreted as scalars, bitmasks, pointers, fds, or command-specific selectors. Some command families use a second-level operation value, such as `PR_CAP_AMBIENT_*`, `PR_SCHED_CORE_*`, `PR_FUTEX_HASH_*`, and `PR_RSEQ_SLICE_EXTENSION_*`.

## Dependencies

The header includes `<linux/types.h>` for fixed-width ABI types in `struct prctl_mm_map`. It also uses `_BITUL()` for CFI flags, which must be provided by the wider UAPI include environment.

## Integration Points

Perf trace uses these constants to decode `prctl` command numbers and nested masks. The ABI connects process management, credentials/capabilities, seccomp, LSM behavior, memory management, architecture-specific thread state, scheduler core isolation, CRIU restore flows, futex internals, rseq, and CFI/shadow-stack enforcement.

## Risks

The major risk is command-specific argument interpretation: the same numeric argument position can mean a pointer, fd, bitmask, selector, or boolean. Several options are architecture-specific or reserved after removal, so tools must not assume all commands are implemented on all kernels. Security-sensitive controls such as no-new-privs, MDWE, seccomp, ptracer, CFI, and shadow stacks can affect process privilege and execution semantics.

## Test and Build Signals

Build signals include successful inclusion wherever `_BITUL` and fixed-width types are visible. Runtime signals include perf trace rendering top-level and nested `prctl` names, architecture tests for SVE/SME/tagged-address/RISC-V/PowerPC controls where available, and security tests validating expected errors for unsupported or invalid combinations.
