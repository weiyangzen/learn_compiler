# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/sched.h

## Purpose

`sched.h` exposes Linux userspace ABI constants for process creation flags, namespace creation, `clone3()` arguments, scheduling policies, and scheduler attribute flags. In perf trace beauty, it provides symbolic decoding for `clone`, `clone3`, `unshare`, and scheduler syscalls.

## Important APIs and Data Structures

- Clone flags include sharing flags (`CLONE_VM`, `CLONE_FS`, `CLONE_FILES`, `CLONE_SIGHAND`, `CLONE_SYSVSEM`, `CLONE_IO`), lifecycle flags (`CLONE_VFORK`, `CLONE_PARENT`, `CLONE_THREAD`, pid/tid flags), tracing flags, namespace flags, and cgroup/pidfd flags.
- `clone3()`-only 64-bit flags include `CLONE_CLEAR_SIGHAND`, `CLONE_INTO_CGROUP`, `CLONE_AUTOREAP`, `CLONE_NNP`, `CLONE_PIDFD_AUTOKILL`, and `CLONE_EMPTY_MNTNS`.
- `CLONE_NEWTIME` overlaps the signal byte and is documented as valid only for unshare/clone3-style use.
- `UNSHARE_EMPTY_MNTNS` is an unshare-only flag sharing the clone flag namespace.
- `struct clone_args` is a size-versioned `clone3()` argument block with 64-bit aligned fields for flags, pidfd/tid pointers, exit signal, stack, TLS, requested TIDs, and target cgroup fd.
- Scheduling policies include `SCHED_NORMAL`, `FIFO`, `RR`, `BATCH`, `IDLE`, `DEADLINE`, and `EXT`.
- `SCHED_FLAG_*` masks define `sched_setattr()` and `sched_getattr()` behavior, including reset-on-fork, deadline reclaim/overrun, keep policy/params, and utilization clamps.

## Control Flow

Process creation syscalls interpret the low signal byte and clone/unshare flags to decide which resources to share, which namespaces to create, and which parent/child synchronization addresses to update. `clone3()` reads `struct clone_args` according to the size supplied by userspace, allowing newer kernels to accept older struct versions. Scheduler syscalls interpret policy values and attribute flags to update or query task scheduling state.

## Dependencies

The header includes `<linux/types.h>` for `__aligned_u64` and fixed-width UAPI types. It avoids kernel-only structures so it can be consumed by userspace tooling and perf decoders.

## Integration Points

Perf trace uses these definitions when displaying clone/unshare flags and scheduler policy/attribute masks. The header also aligns with namespace, cgroup, pidfd, TLS, futex clear-tid, and scheduling subsystems because those syscalls exchange the constants defined here.

## Risks

Several bits have syscall-specific meanings or overlap with `CSIGNAL`; decoding without syscall context can be wrong. `struct clone_args` is versioned by size, so new fields must only be appended and remain 64-bit aligned. Unknown scheduler flags should be preserved in traces because `SCHED_FLAG_ALL` is the current known mask, not a permanent upper bound.

## Test and Build Signals

Build signals include successful compilation with `__aligned_u64` available. Runtime signals include perf trace decoding `clone3()` flags beyond 32 bits, distinguishing `CLONE_NEWTIME` and `CSIGNAL`, and scheduler tests validating that known `SCHED_FLAG_*` masks are rendered while unknown bits remain visible.
