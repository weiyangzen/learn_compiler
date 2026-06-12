# Research: sources/linux/include/uapi/linux/sched.h

## Purpose
`sched.h` defines userspace-visible process creation, namespace, and scheduling constants. It is central to `clone`, `clone3`, `unshare`, `setns`, and scheduler policy/flag operations.

## Important APIs/Data Structures
The header exports `CLONE_*` flags for sharing VM, filesystem, files, signal handlers, thread groups, namespaces, pidfds, TLS, cgroups, and newer clone3-only behavior. `struct clone_args` is the extensible `clone3` argument block with size-version macros. It also defines scheduling policies such as `SCHED_NORMAL`, `SCHED_FIFO`, `SCHED_RR`, `SCHED_BATCH`, `SCHED_IDLE`, `SCHED_DEADLINE`, and `SCHED_EXT`, plus scheduler flags for reset-on-fork, deadline reclaim/overrun, keep-policy/params, and utilization clamping.

## Control Flow
Userspace passes clone flags and optional `clone_args` to process creation syscalls. The kernel validates flag combinations, creates or shares resources, writes TIDs/pidfds when requested, and applies namespace or cgroup placement. Scheduling flags are passed to scheduler syscalls to select policies or preserve specific parameters.

## Dependencies
The header depends on Linux fixed-width types. It is semantically coupled to task management, namespace, cgroup, pidfd, and scheduler subsystems.

## Integration Points
Integration points include libc process/thread wrappers, container runtimes, pidfd-aware supervisors, sandboxing tools, and scheduling utilities.

## Risks
Many clone flags are mutually dependent or invalid in combination; userspace must handle `EINVAL` and kernel feature variation. `clone_args` size negotiation must be correct for forward/backward compatibility. Namespace and cgroup flags are security-sensitive because they change isolation boundaries.

## Test/Build Signals
Signals include UAPI compilation, clone3 size-version tests, namespace creation and unshare tests, pidfd/TID store checks, invalid flag-combination tests, and scheduler policy tests for permission and flag validation.

