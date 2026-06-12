# Research: sources/llvm-project/libc/src/sched/linux/CMakeLists.txt

## Purpose
This CMake file defines build targets and dependency edges for the sched subset so LLVM libc can compile the listed entrypoints and helper libraries in the right platform configuration.

## Important APIs/Data Structures
- Primary symbols: `__sched_getcpucount`, `__sched_getcpuisset`, `__sched_setcpuset`, `__sched_setcpuzero`, `getcpu`, `sched_get_priority_max`, `sched_get_priority_min`, `sched_getaffinity`, `sched_getcpu`, `sched_getparam`, `sched_getscheduler`, `sched_rr_get_interval`, `sched_setaffinity`, `sched_setparam`, `sched_setscheduler`, `sched_yield`.
- Key data structures are `cpu_set_t`, `sched_param`, `pid_t`, `timespec`, and Linux syscall return/errno conventions, depending on the entrypoint.

## Control Flow
- CMake reads the target declarations, associates sources and headers with entrypoint/helper libraries, and exposes dependencies to parent libc build files.

## Dependencies
- Sched files depend on Linux syscall numbers/wrappers, `libc_errno`, public scheduler types, and CPU-set layout helpers.

## Integration Points
- Integrated by parent LLVM libc CMake files, which consume these targets when assembling libc entrypoint object libraries and platform-specific builds.

## Risks
- Kernel differences, cpuset sizes, and syscall return conventions can expose portability or partial-write issues if not tested on Linux builders.
- Negative syscall returns must be converted consistently to `libc_errno` or API-specific return values.

## Test/Build Signals
- Build should compile the CMake targets declared here and resolve all listed dependencies.
- Tests should verify syscall errno mapping, scheduler policy/parameter forwarding, and CPU-set bit/count/zero/set behavior on Linux.
