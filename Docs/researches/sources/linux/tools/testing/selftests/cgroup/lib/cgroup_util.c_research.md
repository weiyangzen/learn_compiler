# Research: sources/linux/tools/testing/selftests/cgroup/lib/cgroup_util.c

## Purpose
This file implements the shared cgroup selftest utility layer. It hides repetitive cgroup path construction, control-file reads and writes, cgroup creation/destruction, process migration, cgroup-aware child execution, mount discovery, and inotify/proc helpers used by the cgroup test binaries.

## Important APIs/Data Structures
Key exported APIs include `read_text()`, `write_text()`, `cg_name()`, `cg_control()`, `cg_read()`, `cg_write()`, `cg_open()`, `cg_create()`, `cg_destroy()`, `cg_enter()`, `cg_run()`, `cg_run_nowait()`, `cg_wait_for_proc_count()`, `cg_killall()`, `clone_into_cgroup()`, `clone_reap()`, `proc_mount_contains()`, `cgroup_feature()`, and `proc_read_text()`. The global `cg_test_v1_named` switches thread and proc path expectations for named cgroup v1 compatibility.

## Control Flow
Most helpers build a pathname from a cgroup directory plus controller file, then perform a small syscall wrapper and normalize errors to negative `errno` or `-1`. `cg_find_root()` scans `/proc/self/mounts` for cgroup v1 or v2 mounts and optionally records the `nsdelegate` mount option. `cg_run_nowait()` first tries `clone3(CLONE_INTO_CGROUP)` through an O_PATH cgroup fd, then falls back to `fork()` plus writing the child pid into `cgroup.procs` if clone3 support is absent.

## Dependencies
The file depends on libc/syscall headers, Linux cgroupfs files, `/proc` files, `clone3_selftests.h`, and the local `cgroup_util.h` declarations. Runtime behavior depends on kernel support for cgroup v2 files, optional v1 named hierarchies, and clone3 feature levels.

## Integration Points
All cgroup C selftests include this utility library through `libcgroup.mk`. Test files use it to set up temporary hierarchies, enter cgroups, spawn workloads, poll `memory.stat`/`cpu.stat`/`cgroup.events`, and perform cleanup.

## Risks
Several helpers assume controller files fit in `PAGE_SIZE` or fixed buffers. `write_text()` opens with `O_APPEND`, matching many cgroup files but still relying on kernel parsing. `cg_destroy()` loops on `EBUSY` by killing tasks, so misuse can terminate workloads in the target cgroup. clone3 fallback behavior intentionally treats `ENOSYS`/`E2BIG` as feature absence.

## Test/Build Signals
The object is built by `lib/libcgroup.mk` into `$(OUTPUT)/lib/cgroup_util.o`. Build failures indicate missing headers or clone3 declarations; runtime skips/failures usually surface through callers when mounts, controllers, or kernel features are unavailable.
