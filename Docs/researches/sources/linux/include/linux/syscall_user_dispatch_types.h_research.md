# Research: sources/linux/include/linux/syscall_user_dispatch_types.h

## Purpose
This header defines the per-task state structure used by syscall user dispatch when generic syscall entry support is available.

## Important APIs/Data Structures
With `CONFIG_GENERIC_ENTRY`, `struct syscall_user_dispatch` contains a userspace `selector`, an allowed address `offset` and `len`, and an `on_dispatch` boolean. Without that configuration, the structure is empty.

## Control Flow
The structure is passive state. Syscall entry and configuration code read or update it to determine whether current execution is inside dispatch handling and which userspace selector/range should control syscall routing.

## Dependencies
The header depends on `linux/types.h` for basic types and `__user` annotation visibility.

## Integration Points
It is included by `syscall_user_dispatch.h` and by task/thread state definitions that embed syscall user dispatch configuration.

## Risks
The empty-struct fallback changes storage and feature availability under configuration. The `selector` is a userspace pointer; implementation code must handle invalid or racing userspace memory safely.

## Test/Build Signals
Build signals include type layout availability under `CONFIG_GENERIC_ENTRY` and empty fallback compilation otherwise. Runtime signals are covered by syscall user dispatch configuration and entry-path tests.
