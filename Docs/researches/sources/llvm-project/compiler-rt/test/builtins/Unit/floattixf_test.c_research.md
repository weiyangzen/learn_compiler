# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/floattixf_test.c

## Purpose
Verifies the compiler-rt builtin `__floattixf` for signed-integer-to-floating conversion. The file is a lit-driven C unit test that links against `%librt`, calls the builtin through an explicit ABI declaration, and returns a failing status when observed behavior differs from the encoded expectation.

## Important APIs/Data Structures
Primary external API: `__floattixf`. The file declares the symbol explicitly before the local helper. Local test helper(s): `test__floattixf`. Important data structures and helper conventions: ABI suffix tokens: `ti` (128-bit integer mode), `xf` (x87 extended-precision long double); uses `make_ti` to construct 128-bit integer expectations.

## Control Flow
The lit `RUN:` line compiles this source with `%clang_builtins`, links `%librt`, and executes the produced binary. `main()` drives the test vectors as a direct sequence of helper calls. The helper invokes `__floattixf`, checks the actual result, prints operand-focused diagnostics on mismatch, and returns nonzero so `main()` fails the executable test. Expected values are embedded as literals in `main()`, often as exact integer values or floating-point representation words rather than recomputed from the host operation.

## Dependencies
Dependencies are the file-local includes `"int_lib.h"`, `<float.h>`, `<stdio.h>`. Lit feature requirements: `librt_has_floattixf`, `x86-target-arch`. The runtime dependency is the matching compiler-rt builtin symbol in `%librt` plus the lit `%run` execution substitution.

## Integration Points
Integrated as a standalone executable in the compiler-rt builtins Unit suite. It exercises the exported ABI symbol `__floattixf` from the built runtime library rather than including implementation code, so failures can indicate implementation defects, missing library exports, wrong target feature detection, or ABI-mismatched entry points.

## Risks
Risk areas include zero, sign or high-bit handling, large boundary values, and rounding around the destination significand precision. Exact bit-pattern comparisons make these tests sensitive to floating-point format, long-double mode, NaN payload rules, target support for `int128`/complex/VFP/x87 features, and undefined or implementation-defined C behavior near signed overflow boundaries.

## Test/Build Signals
Run command(s): `%clang_builtins %s %librt -o %t && %run %t`. Feature requirements: `librt_has_floattixf`, `x86-target-arch`. Approximate explicit helper call sites: 68.
