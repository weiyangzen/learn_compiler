# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/fixunstfti_test.c

## Purpose
This file is the driver for testing `__fixunstfti`, the unsigned conversion from PowerPC IBM double-double `long double` to `__uint128_t`. It mirrors the signed 128-bit driver structure but checks unsigned conversion results.

## Important APIs/Data Structures
- `ldUnion`: local union overlaying `long double`, a two-element `double` array, and two 64-bit integer views.
- `__uint128_t __fixunstfti(long double)`: external builtin under test.
- `testList` and `numTests`: imported from `fixunstfti_test.h`.
- `expectedResult` and `computedResult`: direct unsigned 128-bit values compared for equality.

## Control Flow
`main` loops through the imported test list. For each test, it writes `hiInput` and `loInput` into the two double slots of `ldUnion`, calls `__fixunstfti(ldInput.ld)`, and compares the returned `__uint128_t` to the expected value. A mismatch prints the input and both 128-bit values split into high and low 64-bit words, then returns `1`; otherwise the program returns `0`.

## Dependencies
- Includes `<stdint.h>`, `<stdio.h>`, and `fixunstfti_test.h`.
- Lit metadata contains both `UNSUPPORTED: target-is-powerpc64le` and `REQUIRES: target-is-powerpc64le`, so the test is effectively disabled under normal lit scheduling.
- The runtime dependency is `%librt`, which must provide `__fixunstfti`.

## Integration Points
This driver connects the unsigned 128-bit conversion vector table to the compiler-rt builtin implementation. It shares the same IBM double-double layout assumptions as the signed 128-bit conversion tests.

## Risks
- The contradictory lit target directives are the biggest risk because they prevent this coverage from running.
- The included `fixunstfti_test.h` is outside this work item, so this report treats it only as the provider of `testList` and `numTests`.
- The high/low double array ordering is ABI-sensitive and must match the target's `long double` representation.

## Test/Build Signals
When enabled, a passing run compiles, links, executes every imported vector, and exits with status zero. Failures print `Error for __fixunstfti` and show expected/computed `__uint128_t` values as two 64-bit hexadecimal halves.
