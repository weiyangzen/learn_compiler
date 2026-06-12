# Research: sources/gcc/libsanitizer/tsan/tsan_flags.h

## Purpose
Declares the TSan runtime flag structure and its initialization entry point, while remaining safe for inclusion in user code.

## Important APIs/Data Structures
- Apple-only `enum LockDuringWriteSetting`.
- `struct Flags : DDFlags` with fields materialized from `tsan_flags.inc`.
- Methods `SetDefaults()` and `ParseFromString(const char *str)` declaration.
- `InitializeFlags(Flags *flags, const char *env, const char *env_option_name = nullptr)`.

## Control Flow
The header itself is declarative. Runtime initialization code fills the `Flags` struct from defaults and parsed options, and downstream runtime code reads those fields to choose behavior.

## Dependencies
Depends on common sanitizer flags and deadlock-detector flag interfaces.

## Integration Points
Included by both the runtime and potentially user-facing or shared headers, which explains the note about safe inclusion outside the runtime itself.

## Risks
Because it may be included into user code, changes to exposed enums or struct layout can ripple outward. The struct’s exact fields are controlled by the macro file, so the header and `tsan_flags.inc` must stay aligned.

## Test/Build Signals
Compilation of both runtime and any user-facing consumers is the first signal. Runtime flag parsing tests validate that the struct layout and registration logic remain consistent.
