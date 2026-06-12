# Research: sources/linux/include/linux/user-return-notifier.h

## Purpose
Defines an architecture-gated notifier mechanism for callbacks that run when a task is returning to user mode. It lets subsystems register per-task hooks that fire at a precise user-return boundary.

## Important APIs/Data Structures
The enabled path defines `user_return_notifier` with a callback and list node plus registration, unregistration, propagation, firing, and clear helpers. The disabled path provides an empty type and no-op inline functions.

## Control Flow
A subsystem registers a notifier on the current task. During context switch or task propagation, notifier state can be propagated to the next task as required by the architecture. On return to user mode, `fire_user_return_notifiers` invokes callbacks and clear helpers remove task-local state.

## Dependencies
Includes `linux/list.h` and `linux/sched.h` when `CONFIG_USER_RETURN_NOTIFIER` is enabled. It depends on architecture return-to-user hooks to call the firing function.

## Integration Points
Used by low-level subsystems that must defer work until just before returning to userspace, often because CPU or task state needs to be restored after kernel execution.

## Risks
Callbacks execute in a sensitive path close to userspace return and must avoid sleeping or expensive work unless explicitly safe. Missing clear/unregister calls can leave stale list entries. Disabled stubs mean feature users must be robust across configurations.

## Test/Build Signals
Build signals include configs with and without `CONFIG_USER_RETURN_NOTIFIER`. Runtime validation should cover registration, callback ordering, task switch propagation, unregister during task exit, and no-op behavior when disabled.
