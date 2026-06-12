# Research: sources/linux/arch/powerpc/kernel/secvar-ops.c

## Purpose
This file is a minimal registration point for the PowerPC secure-variable backend. It publishes a single global `secvar_ops` pointer exactly once.

## Important APIs/Data Structures
- `const struct secvar_operations *secvar_ops`: architecture-global backend vtable.
- `set_secvar_ops(const struct secvar_operations *ops)`: one-time registration function.

## Control Flow
- `set_secvar_ops()` checks whether `secvar_ops` was already set.
- If a backend was previously registered, the function warns once and returns `-EBUSY`.
- Otherwise it stores the pointer and returns success.

## Dependencies
- `asm/secvar.h` for the backend interface definition.
- `ro_after_init` and warning helpers from core kernel headers.

## Integration Points
- Backend implementations must call `set_secvar_ops()` before late sysfs initialization in `secvar-sysfs.c`.
- All consumers of secure variables indirectly depend on this file because they read `secvar_ops`.

## Risks
- Registration is write-once; there is no replacement or unregister path.
- If registration happens too late, consumers will see `NULL` and skip setup.

## Test/Build Signals
- No initcall or direct test hook exists.
- The main observable behavior is whether `secvar-sysfs.c` finds a non-NULL backend and whether duplicate registrations are rejected.
