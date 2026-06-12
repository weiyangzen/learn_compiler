# Research: sources/linux/tools/testing/selftests/arm64/bti/teststubs.S

## Purpose
This assembly file defines BTI target functions with different landing-pad hints for the BTI branch matrix.

## Important APIs/Data Structures
It exports `bti_none_func`, `bti_c_func`, `bti_j_func`, `bti_jc_func`, `paciasp_func`, and `nohint_func`. It uses `bti`, `paciasp`, and `autiasp` macros from `assembler.h`.

## Control Flow
Each function immediately executes its landing-pad hint sequence and returns. `paciasp_func()` signs/authenticates the return address before returning.

## Dependencies
It depends on `assembler.h` and the build-time `BTI` value for property-note emission.

## Integration Points
`test.c` calls these functions indirectly through trampolines declared in `btitest.h`.

## Risks
The semantics are intentionally minimal; any added prologue could change the first landing instruction and invalidate the test.

## Test/Build Signals
Runtime TAP results identify whether each stub accepted or rejected `br`/`blr` entry as expected.
