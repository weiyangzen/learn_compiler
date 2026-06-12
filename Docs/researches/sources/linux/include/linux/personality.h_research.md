# Research: sources/linux/include/linux/personality.h

## Purpose
Provides kernel-side convenience macros around process personality values and imports the UAPI personality definitions.

## Important APIs/Data Structures
`personality(pers)` masks a personality word with `PER_MASK` to return the base personality without flags. `set_personality(pers)` writes the current task's `personality` field.

## Control Flow
Code reads a personality value, normalizes it with `personality()`, or updates the running task through `set_personality()`. There are no functions or synchronization in this header.

## Dependencies
Includes `uapi/linux/personality.h` for `PER_MASK` and personality constants, and assumes `current` is available to includers using `set_personality()`.

## Integration Points
Execution, binary-format, compatibility, and process setup code use these macros to interpret and update personality flags.

## Risks
`set_personality()` has no validation or locking; callers must ensure the new value is valid for the current execution context. Masking with `PER_MASK` intentionally drops flags, so it should not be used where full personality flags matter.

## Test/Build Signals
Compile coverage should include files where `current` is visible. Behavioral tests should cover personality changes during exec/compat flows and verify flag masking.
