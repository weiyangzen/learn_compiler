# Research: sources/linux/security/landlock/id.h

## Purpose
Declares Landlock ID initialization and allocation functions for audit-enabled builds and provides no-op initialization otherwise.

## Important APIs and Data Structures
- `landlock_init_id()` seeds the ID counter when `CONFIG_AUDIT` is enabled.
- `landlock_get_id_range()` reserves one or more unique IDs when audit is enabled.
- Audit-off builds provide only a no-op `landlock_init_id()` because IDs are not used.

## Control Flow
Setup code can call `landlock_init_id()` unconditionally. Audit-only code calls `landlock_get_id_range()` for domain metadata.

## Dependencies
Depends on `CONFIG_AUDIT` guards matching `id.c` object inclusion.

## Integration Points
Included by `setup.c` and `domain.c`. The Makefile includes `id.o` only with `CONFIG_AUDIT`.

## Risks
Calling `landlock_get_id_range()` from non-audit code would fail to compile in audit-off builds, which is intentional and keeps ID use scoped to logging.

## Test/Build Signals
Build both audit-on and audit-off configurations to validate declarations and stubs. KUnit tests live in `id.c`.
