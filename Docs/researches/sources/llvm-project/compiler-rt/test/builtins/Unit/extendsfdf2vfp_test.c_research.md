# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/extendsfdf2vfp_test.c

## Purpose
Verifies the compiler-rt builtin `__extendsfdf2vfp` for floating-point widening conversion. The file is a lit-driven C unit test that links against `%librt`, calls the builtin through an explicit ABI declaration, and returns a failing status when observed behavior differs from the encoded expectation.

## Important APIs/Data Structures
Primary external API: `__extendsfdf2vfp`. The file declares the symbol explicitly before the local helper. Local test helper(s): `test__extendsfdf2vfp`. Important data structures and helper conventions: ABI suffix tokens: `sf` (single-precision float), `df` (double-precision float).

## Control Flow
The lit `RUN:` line compiles this source with `%clang_builtins`, links `%librt`, and executes the produced binary. `main()` drives the test vectors as a direct sequence of helper calls. The helper invokes `__extendsfdf2vfp`, checks the actual result, prints operand-focused diagnostics on mismatch, and returns nonzero so `main()` fails the executable test. For this VFP ABI variant, the helper recomputes the expected result with the host C operation and compares the builtin result to that value, making the test mainly an ABI/lowering check.

## Dependencies
Dependencies are the file-local includes `"int_lib.h"`, `<stdio.h>`, `<stdlib.h>`, `<math.h>`. Lit feature requirements: `librt_has_extendsfdf2vfp`. The runtime dependency is the matching compiler-rt builtin symbol in `%librt` plus the lit `%run` execution substitution.

## Integration Points
Integrated as a standalone executable in the compiler-rt builtins Unit suite. It exercises the exported ABI symbol `__extendsfdf2vfp` from the built runtime library rather than including implementation code, so failures can indicate implementation defects, missing library exports, wrong target feature detection, or ABI-mismatched entry points.

## Risks
Risk areas include NaN quieting/payload preservation, infinities, signed zero, normals, subnormals, and exact widened bit representations. Exact bit-pattern comparisons make these tests sensitive to floating-point format, long-double mode, NaN payload rules, target support for `int128`/complex/VFP/x87 features, and undefined or implementation-defined C behavior near signed overflow boundaries.

## Test/Build Signals
Run command(s): `%clang_builtins %s %librt -o %t && %run %t`. Feature requirements: `librt_has_extendsfdf2vfp`. Approximate explicit helper call sites: 5.
