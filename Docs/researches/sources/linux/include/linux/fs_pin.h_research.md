# Research: sources/linux/include/linux/fs_pin.h

## Purpose
`fs_pin.h` defines a small pin object used to attach killable filesystem references to mounts.

## Important APIs/Data Structures
`struct fs_pin` contains a wait queue, hlist node, owning mount pointer, and `kill()` callback. `init_fs_pin()` initializes the wait queue, clears mount/node state, and records the callback. External APIs are `pin_remove()`, `pin_insert()`, and `pin_kill()`.

## Control Flow
Callers initialize a pin, insert it into a `vfsmount`, and later remove or kill it. `pin_kill()` is expected to run the callback and wake waiters as appropriate in the implementation.

## Dependencies
It includes `linux/wait.h` and forward-declares `struct vfsmount`.

## Integration Points
Superblocks contain `s_pins`, so mount teardown and filesystem-private long-lived references can coordinate through this pin abstraction.

## Risks
Pins can delay unmount or teardown if not removed or killed. The callback must be safe in teardown context and must not assume the mount remains fully live after removal starts.

## Test/Build Signals
Build signals come from mount and filesystem teardown users. Runtime signals include unmount completion, absence of leaked pins, and correct wakeup of waiters.
