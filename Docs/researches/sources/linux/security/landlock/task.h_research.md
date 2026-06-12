# Research: sources/linux/security/landlock/task.h

## Purpose
This header declares the Landlock task hook registration entry point. It is a narrow interface used by Landlock setup code to install ptrace, Unix socket, and signal-related LSM hooks implemented in `task.c`.

## Important APIs/Data Structures
- `landlock_add_task_hooks()` is declared with `__init`, indicating it is intended for initialization-time hook registration only.
- The include guard `_SECURITY_LANDLOCK_TASK_H` prevents duplicate declarations.

## Control Flow
There is no executable control flow in this header. The declaration enables an initializer to call into `task.c`, where the static hook table is registered with the LSM framework.

## Dependencies
The header has no explicit includes. It relies on the includer having access to the `__init` annotation, which is common in kernel initialization code.

## Integration Points
Its only integration point is the Landlock initialization path. It keeps the hook-registration function visible without exposing the individual hook functions or hook table.

## Risks
The interface is intentionally small, so the main risk is mismatch with the implementation signature in `task.c`. Because the function is `__init`, calling it after initialization would be invalid.

## Test/Build Signals
Compilation validates the declaration/definition match. Runtime behavior is covered indirectly by tests that confirm Landlock task hooks are active after Landlock initialization.
