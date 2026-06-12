# Research: sources/linux/include/linux/bug.h

## Purpose
Defines generic bug and warning reporting interfaces, optional generic bug-table helpers, and a data-corruption check helper that can warn or terminate depending on configuration.

## Important APIs/Data Structures
`enum bug_trap_type` classifies no trap, warning, and bug. APIs include `find_bug()`, `report_bug()`, `report_bug_entry()`, `bug_get_file_line()`, `generic_bug_clear_once()`, `mem_dump_obj()`, and `CHECK_DATA_CORRUPTION()`.

## Control Flow
`MAYBE_BUILD_BUG_ON()` chooses `BUILD_BUG_ON()` for compile-time constants and `BUG_ON()` otherwise. Generic bug helpers are real under `CONFIG_GENERIC_BUG`; stubs return conservative defaults otherwise. `CHECK_DATA_CORRUPTION()` evaluates a condition, optionally dumps an object, then warns or calls `BUG()`.

## Dependencies
Includes architecture bug definitions, compiler helpers, and build-time assertion macros.

## Integration Points
Used broadly by kernel assertions, trap handlers, warning paths, and corruption checks in data-structure code.

## Risks
`BUG()` is fatal and should only be used when continuing is unsafe. The corruption macro's return value is marked for checking, so callers must act on it.

## Test/Build Signals
Build coverage depends on architecture bug support and `CONFIG_GENERIC_BUG`. Tests should verify warning table reporting and configuration-specific corruption behavior.
