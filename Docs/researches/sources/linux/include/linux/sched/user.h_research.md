# Research: sources/linux/include/linux/sched/user.h

## Purpose
Defines per-UID user accounting state and helpers for UID lookup, allocation, reference counting, and freeing.

## Important APIs/Data Structures
Defines `struct user_struct`, `uids_sysfs_init()`, `find_user()`, `root_user`, `INIT_USER`, `alloc_uid()`, `get_uid()`, and `free_uid()`.

## Control Flow
UID users are looked up or allocated by kuid. `get_uid()` increments the embedded refcount and `free_uid()` releases it. The structure tracks resources such as epoll watches, unix in-flight files, pipe buffers, locked VM, watch queues, and a per-user ratelimit depending on config.

## Dependencies
Includes uid/gid, atomic, percpu counter, refcount, and ratelimit headers; depends on EPOLL, PERF/BPF/NET/IO_URING/VFIO/IOMMUFD, and WATCH_QUEUE configs.

## Integration Points
Used by process credentials, resource accounting, sysfs UID exposure, pipe/unix socket accounting, locked memory limits, and per-user rate limiting.

## Risks
Resource counters are config-dependent; users must guard fields by the same configs. Reference counting must pair `get_uid()`/`free_uid()` to avoid leaks or use-after-free.

## Test/Build Signals
Build with resource feature combinations. Runtime signals include UID allocation/free stress, per-user resource limits, and sysfs UID initialization.
