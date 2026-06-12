# Research: sources/llvm-project/libc/src/sched/linux/sched_getscheduler.cpp

## Purpose
This Linux source implements `sched_getscheduler` for scheduler/CPU-affinity support, mostly by adapting POSIX APIs to Linux syscalls or CPU-set bit operations.

## Important APIs/Data Structures
- Primary symbols: `sched_getscheduler`.
- Key data structures are `cpu_set_t`, `sched_param`, `pid_t`, `timespec`, and Linux syscall return/errno conventions, depending on the entrypoint.
- Direct includes: `src/sched/sched_getscheduler.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `hdr/types/pid_t.h`, `sys/syscall.h`.

## Control Flow
- The implementation either calls the named Linux scheduler syscall and translates negative returns through `libc_errno`, or manipulates CPU-set bits directly for helper entrypoints.

## Dependencies
- Sched files depend on Linux syscall numbers/wrappers, `libc_errno`, public scheduler types, and CPU-set layout helpers.
- Direct include surface: `src/sched/sched_getscheduler.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `hdr/types/pid_t.h`, `sys/syscall.h`.

## Integration Points
- Integrated as part of the LLVM libc sched subsystem; public callers reach `sched_getscheduler` through libc ABI headers while this source connects to internal support code.

## Risks
- Kernel differences, cpuset sizes, and syscall return conventions can expose portability or partial-write issues if not tested on Linux builders.
- Negative syscall returns must be converted consistently to `libc_errno` or API-specific return values.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for sched_getscheduler.
- Tests should verify syscall errno mapping, scheduler policy/parameter forwarding, and CPU-set bit/count/zero/set behavior on Linux.
