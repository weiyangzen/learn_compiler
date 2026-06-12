# Research: sources/linux/fs/fs_pin.c

## Purpose
`fs_pin.c` manages `struct fs_pin` objects that attach cleanup callbacks to mounts and superblocks. Pins let shutdown paths find active resources, invoke their kill callbacks, and wait until concurrent removal or killing has completed.

## Important APIs and Data Structures
The exposed helpers are `pin_insert()`, `pin_remove()`, `pin_kill()`, `mnt_pin_kill()`, and `group_pin_kill()`. Each `struct fs_pin` participates in two hlist memberships, `m_list` for the mount and `s_list` for the superblock, has a wait queue, a `done` state, and a `kill()` callback. A single static `pin_lock` protects membership changes.

## Control Flow
`pin_insert()` links a pin into both the real mount's `mnt_pins` list and the superblock's `s_pins` list. `pin_remove()` unlinks both lists, marks `done = 1`, and wakes waiters. `pin_kill()` runs under an incoming RCU read-side assumption: if the pin is live, it marks `done = -1`, drops RCU, and calls the pin's `kill()` callback. If another thread is already killing it, callers wait on the pin waitqueue until `pin_remove()` signals completion. `mnt_pin_kill()` and `group_pin_kill()` repeatedly take the first pin from a mount or group hlist and pass it to `pin_kill()`.

## Dependencies
The file depends on `linux/fs.h`, scheduler and waitqueue primitives, RCU, hlist operations, and mount internals from `mount.h` and `internal.h`.

## Integration Points
Mount teardown paths use `mnt_pin_kill()` to drain mount-specific pins. Superblock or peer-group cleanup paths use `group_pin_kill()` over `s_pins` or equivalent lists. The pin callback is supplied by the subsystem owning the pinned resource.

## Risks
The state machine around `done` is compact and concurrency-sensitive. Callers must honor the RCU contract around `pin_kill()`, and `kill()` callbacks must eventually remove the pin so waiters can progress. Incorrect hlist manipulation or missing wakeups could leave unmount or shutdown paths stuck.

## Test/Build Signals
There are no local self-tests in this file. Useful signals are lockdep/RCU warnings, unmount stress tests, and any filesystem teardown test that exercises pinned objects under concurrent removal.
