# Research: sources/linux/kernel/user-return-notifier.c

## Purpose

`user-return-notifier.c` provides a per-CPU callback list for code that needs notification just before the current task returns to user space.

## Important APIs/Data Structures

- `user_return_notifier_register()` adds a notifier to the current CPU list and sets `TIF_USER_RETURN_NOTIFY`.
- `user_return_notifier_unregister()` removes a notifier and clears the thread flag when the per-CPU list becomes empty.
- `fire_user_return_notifiers()` invokes all registered `on_user_return` callbacks.
- `return_notifier_list` is a per-CPU `hlist_head`.

## Control Flow

Registration is expected in atomic context. It marks the current task thread flag so the return-to-user path knows work exists, then links the notifier into the current CPU list. Unregistration deletes the node and clears the flag if no notifiers remain on that CPU. Firing callbacks disables migration through `get_cpu_var()`, walks the per-CPU hlist safely, calls each notifier, then releases the CPU variable.

## Dependencies

The file depends on per-CPU data, scheduler thread flags, hlist helpers, export symbols, and the user-return-notifier interface definitions.

## Integration Points

Architecture or generic return-to-user code calls `fire_user_return_notifiers()` when `TIF_USER_RETURN_NOTIFY` is set. Subsystems register `struct user_return_notifier` instances to hook that transition.

## Risks

Registration and unregistration must occur from the same CPU as documented; otherwise the per-CPU hlist and thread flag can diverge. Callbacks run in atomic context and must not sleep. Safe iteration allows callbacks to unregister while firing, but callback lifetime remains the caller's responsibility.

## Test/Build Signals

Runtime checks include registering multiple notifiers on one CPU, unregistering the last notifier and observing flag clear, callbacks unregistering themselves during firing, and confirming callbacks run only on return-to-user paths.
