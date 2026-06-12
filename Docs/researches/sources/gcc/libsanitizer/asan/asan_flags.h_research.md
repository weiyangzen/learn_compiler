# Research: sources/gcc/libsanitizer/asan/asan_flags.h

## Purpose
This header declares the ASan runtime flag storage and initialization API. It is the central declaration site for the per-process `Flags` object used across allocator, reporting, stack, global, and interception code.

## Important APIs/Data Structures
`struct Flags` expands all entries from `asan_flags.inc` into concrete fields and provides `SetDefaults()`. The header also declares `asan_flags_dont_use_directly`, the `flags()` accessor, and `InitializeFlags()`.

## Control Flow
The header itself has no runtime logic, but it defines the expected lifecycle: create static storage, populate defaults, parse overrides, and then let other runtime units read `flags()` as the live configuration.

## Dependencies
It depends on sanitizer internal definitions and the flag parser declarations, plus the macro list in `asan_flags.inc`. The comments explicitly describe the override precedence model, which is implemented in `asan_flags.cpp`.

## Integration Points
Nearly every ASan runtime unit includes this header. `asan_allocator.cpp`, `asan_globals.cpp`, `asan_errors.cpp`, `asan_fake_stack.cpp`, and platform files all read from `flags()`, while `asan_activation.cpp` treats part of this state as reconfigurable after deactivation.

## Risks
Because `Flags` is expanded from a macro include, field additions or removals change the internal ABI for every user of `flags()`. Any mismatch between comments, field names, and parser registration would surface as incorrect runtime behavior rather than as local header problems.

## Test/Build Signals
Compile success across many includers is the main build signal. Runtime signal comes from `InitializeFlags()` successfully producing valid values for all fields before other subsystems rely on them.
