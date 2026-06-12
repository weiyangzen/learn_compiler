# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ffsdi2_test.c

## Purpose
Verifies the compiler-rt builtin `__ffsdi2` for find-first-set bit scan. The file is a lit-driven C unit test that links against `%librt`, calls the builtin through an explicit ABI declaration, and returns a failing status when observed behavior differs from the encoded expectation.

## Important APIs/Data Structures
Primary external API: `__ffsdi2`. The file declares the symbol explicitly before the local helper. Local test helper(s): `test__ffsdi2`. Important data structures and helper conventions: ABI suffix tokens: `di` (64-bit integer mode).

## Control Flow
The lit `RUN:` line compiles this source with `%clang_builtins`, links `%librt`, and executes the produced binary. `main()` drives the test vectors as a direct sequence of helper calls. The helper invokes `__ffsdi2`, checks the actual result, prints operand-focused diagnostics on mismatch, and returns nonzero so `main()` fails the executable test. Expected values are embedded as literals in `main()`, often as exact integer values or floating-point representation words rather than recomputed from the host operation.

## Dependencies
Dependencies are the file-local includes `"int_lib.h"`, `<stdio.h>`. Lit feature requirements: `librt_has_ffsdi2`. The runtime dependency is the matching compiler-rt builtin symbol in `%librt` plus the lit `%run` execution substitution.

## Integration Points
Integrated as a standalone executable in the compiler-rt builtins Unit suite. It exercises the exported ABI symbol `__ffsdi2` from the built runtime library rather than including implementation code, so failures can indicate implementation defects, missing library exports, wrong target feature detection, or ABI-mismatched entry points.

## Risks
Risk areas include zero input, first-bit positions in the low word, high-bit positions, and multiword 64/128-bit positions. Exact bit-pattern comparisons make these tests sensitive to floating-point format, long-double mode, NaN payload rules, target support for `int128`/complex/VFP/x87 features, and undefined or implementation-defined C behavior near signed overflow boundaries.

## Test/Build Signals
Run command(s): `%clang_builtins %s %librt -o %t && %run %t`. Feature requirements: `librt_has_ffsdi2`. Approximate explicit helper call sites: 15.
