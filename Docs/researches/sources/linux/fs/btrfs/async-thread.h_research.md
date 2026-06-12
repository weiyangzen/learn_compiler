# Research: sources/linux/fs/btrfs/async-thread.h

## Purpose
This header declares the Btrfs asynchronous workqueue API and defines `struct btrfs_work`, the work item embedded by Btrfs subsystems that need queued asynchronous execution and optional ordered completion.

## Important APIs/Data Structures
- `btrfs_func_t` is the primary work callback type.
- `btrfs_ordered_func_t` is the ordered callback type and receives a `bool` indicating completion/free phase semantics.
- `struct btrfs_work` contains the primary and ordered callbacks, embedded `struct work_struct`, ordered-list node, owning `struct btrfs_workqueue *`, and internal flags.
- Public functions cover workqueue allocation, ordered allocation, work initialization, queueing, destruction, max-active updates, owner queries, congestion checks, and flushing.

## Control Flow
The header itself is declarative, but it defines the lifecycle expected by `async-thread.c`: callers initialize a `btrfs_work` with callbacks, queue it on a `btrfs_workqueue`, and optionally rely on ordered callbacks to run in queue insertion order after primary callbacks finish. The comment in `struct btrfs_work` marks fields below callbacks as internal and not safe for external mutation.

## Dependencies
The header depends on compiler attributes, Linux workqueue definitions, Linux list definitions, and forward declarations of Btrfs workqueue/filesystem structures.

## Integration Points
This is the public internal interface used by Btrfs modules that need asynchronous work. It is paired with `async-thread.c`, which implements all declared functions, and is compiled as part of the core Btrfs object list in the Makefile.

## Risks
- Callers must not touch internal fields after initialization/queueing, because `async-thread.c` uses them for ordering, ownership, and lifetime.
- Ordered callback semantics require the callback to understand the `bool` phase argument; misuse can cause leaks or premature frees.
- Work item storage must remain valid until the implementation’s completion/free path has finished.
- Owner query helpers assume the work item has already been associated with a queue.

## Test/Build Signals
Signals include successful compilation of all users against the declared signatures, ordered and unordered work item lifecycle tests, congestion query tests, and static analysis for callback signature mismatches.
