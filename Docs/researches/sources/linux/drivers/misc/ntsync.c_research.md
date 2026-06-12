# Research: sources/linux/drivers/misc/ntsync.c

## Purpose
`ntsync.c` implements a misc driver that provides NT-style synchronization primitives to user space. A `/dev/ntsync` file creates an isolated namespace; ioctls create semaphore, mutex, and event objects backed by anonymous files and implement wait-any/wait-all semantics with NT-compatible state transitions.

## Important APIs/data structures
`struct ntsync_device` represents one namespace and owns `wait_all_lock`. `struct ntsync_obj` represents a semaphore, mutex, or event and stores per-type state plus any/all waiter lists. `struct ntsync_q` and `struct ntsync_q_entry` represent pending waits. UAPI structures and commands come from `<uapi/linux/ntsync.h>`, including create, read, release/unlock/kill/set/reset/pulse, and wait ioctls.

## Control flow
Opening `/dev/ntsync` allocates a namespace. Create ioctls allocate an object, initialize type-specific state, and return an anonymous file descriptor. Object ioctls mutate or read object state under the appropriate locks and then wake waiters. Wait-any queues the task on each object, checks objects in order, sleeps with optional absolute realtime/monotonic timeout, unqueues, and returns the signaled index. Wait-all queues under the device-wide lock, uses `all_hint` to coordinate wake paths, atomically locks all objects via `dev_locked`, consumes all signaled states together, and handles optional alert events.

## Dependencies
The driver depends on miscdevice, anon inodes, file references, spinlocks, mutexes, atomics, hrtimers, scheduler/signal APIs, overflow helpers, and the ntsync UAPI header.

## Integration points
User space interacts through `/dev/ntsync` and anonymous object fds. Poll/read are not used; the synchronization contract is ioctl-based. Object references rely on `struct file` reference counting, and created objects hold a reference to the namespace file.

## Risks
The locking model is subtle: single-object operations use `obj->lock`, while wait-all uses `dev->wait_all_lock` plus `obj->dev_locked`. Incorrect changes could deadlock or violate atomic wait-all consumption. Owner-dead mutex state affects return values (`-EOWNERDEAD`). Timeout handling treats `U64_MAX` as infinite and uses absolute hrtimer time. Inputs must reject duplicate wait-all objects and invalid alert/object fds.

## Test/build signals
Build requires the ntsync UAPI definitions. Runtime signals include `/dev/ntsync` creation, creating all object types, semaphore release overflow checks, recursive mutex behavior, event manual/auto reset behavior, wait-any ordering including alerts, wait-all atomic acquisition, timeout, signal interruption, and namespace isolation across opened device files.
