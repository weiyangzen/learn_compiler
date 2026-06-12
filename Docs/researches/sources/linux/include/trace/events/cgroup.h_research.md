# Research: sources/linux/include/trace/events/cgroup.h

## Purpose
This header defines the `cgroup` trace system for hierarchy lifecycle, cgroup lifecycle, task migration, populated/frozen notifications, and rstat lock behavior.

## Important APIs/Data Structures
Event classes are `cgroup_root`, `cgroup`, `cgroup_migrate`, `cgroup_event`, and `cgroup_rstat`. Events include root setup/destroy/remount, mkdir/rmdir/release/rename/freeze/unfreeze, task attach/transfer, populated/frozen notifications, and rstat lock contended/locked/unlock.

## Control Flow
Tracepoints snapshot hierarchy id, subsystem mask, root name, cgroup id, level, path, destination path, task pid/comm, notification values, CPU, and lock contention state. Shared classes keep lifecycle events ABI-consistent while preserving distinct event names.

## Dependencies
It includes `linux/cgroup.h` and `linux/tracepoint.h`, and uses `cgroup_id()` plus fields from `struct cgroup`, `struct cgroup_root`, and `struct task_struct`.

## Integration Points
Cgroup core code can expose hierarchy mutations, process migration, state notifications, and rstat locking under `cgroup:*`, useful for container, scheduler, and resource-controller diagnostics.

## Risks
Path and task names are copied at trace time; stale or partial paths from callers would be reflected directly. Rstat events can be hot when lock contention tracing is enabled.

## Test/Build Signals
Signals include generated event formats for all classes, correct cgroup ids and hierarchy ids in output, and runtime traces during cgroup creation, migration, freeze/unfreeze, and rstat flush/lock operations.
