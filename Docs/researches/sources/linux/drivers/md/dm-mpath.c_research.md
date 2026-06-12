# Research: sources/linux/drivers/md/dm-mpath.c

## Purpose
`dm-mpath.c` implements the Device Mapper `multipath` target. It routes I/O across multiple paths grouped into priority groups, handles path failure/reinstatement, queues or fails I/O when no path is available, and coordinates hardware handler path-group initialization.

## Important APIs/Data Structures
`struct multipath` is the main target context, holding priority groups, current/next groups, queued bios, work items, timers, flags, hardware-handler state, and queueing policy. `struct priority_group` owns a path selector and `pgpath` list. `struct pgpath` wraps `struct dm_path` with path state, fail counters, and activation work. `struct dm_mpath_io` stores per-I/O timing and selected path details. The target callback table includes constructor/destructor, request and bio mapping, end I/O, suspend/resume, status, message, ioctl, device iteration, busy, and I/O hints.

## Control Flow
Construction parses features, optional hardware handler, path selector, priority groups, and paths, then allocates per-bio/request metadata and workqueues. Mapping chooses a path through the active priority group's selector; if no usable path exists, it may queue, push back, or fail I/O depending on flags and timeout. Completion paths report success/failure to selectors and hardware handlers, retry or fail failed I/O, and can trigger path activation/offline work. Messages such as fail, reinstate, switch group, bypass group, and queue-if-no-path mutate state under locks. Suspend drains queued work; resume reinstates saved queueing behavior and probes/activates paths.

## Dependencies
The file depends on Device Mapper target internals, request and bio mapping, workqueues, timers, path-selector registration (`dm-path-selector.h`), hardware handler/scsi device-handler APIs, blk-mq queueing behavior, atomic flags, spinlocks, mutexes, and module parameters.

## Integration Points
The target registers as `multipath`. It consumes path selector modules through `dm_get_path_selector()` and calls selector methods for path choice, status, fail/reinstate, and I/O accounting. It exposes `dm_pg_init_complete()` for hardware handler callbacks via `dm-mpath.h`. It emits table events so userspace multipath tooling can react to path or group changes.

## Risks
This file has many asynchronous state transitions: queued bios, path activation work, path-group init work, queue-if-no-path timers, and table events must stay synchronized. Incorrect queueing policy can hang I/O indefinitely or fail it too aggressively. Selector and hardware-handler errors affect active group choice. Path failure handling must avoid using dead paths while still allowing reinstatement and probing.

## Test/Build Signals
Build requires the path-selector registry and relevant DM request/bio infrastructure. Runtime signals include successful table parsing for multiple groups, correct status/table output, path fail/reinstate messages, queue-if-no-path timeout behavior, hardware-handler initialization callbacks, selector accounting through start/end I/O, and suspend/resume without leaked queued I/O.
