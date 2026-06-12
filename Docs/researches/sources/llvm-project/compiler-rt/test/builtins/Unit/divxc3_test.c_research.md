# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/divxc3_test.c

## Purpose
Verifies the compiler-rt builtin `__divxc3` for division. The file is a lit-driven C unit test that links against `%librt`, calls the builtin through an explicit ABI declaration, and returns a failing status when observed behavior differs from the encoded expectation. It focuses on complex arithmetic semantics across finite and exceptional real/imaginary components.

## Important APIs/Data Structures
Primary external API: `__divxc3`. The file declares the symbol explicitly before the local helper. Local test helper(s): `test__divxc3`. `classify()` maps complex numbers into zero, nonzero, infinity, NaN, and mixed nonzero/NaN categories. Important data structures and helper conventions: ABI suffix tokens: `xc` (extended-precision complex); uses C99 complex values and real/imaginary component classification.

## Control Flow
The lit `RUN:` line compiles this source with `%clang_builtins`, links `%librt` and `-lm`, and executes the produced binary. `main()` drives the test vectors through loops over representative real and imaginary component classes. The helper invokes `__divxc3`, checks the actual result, prints operand-focused diagnostics on mismatch, and returns nonzero so `main()` fails the executable test. For complex division, ordinary finite cases are checked with the mathematical quotient formula and relative error, while exceptional inputs are checked by classifying the result category.

## Dependencies
Dependencies are the file-local includes `"int_lib.h"`, `<math.h>`, `<complex.h>`, `<stdio.h>`. Lit feature requirements: `librt_has_divxc3`, `x86-target-arch`, `c99-complex`. Unsupported filters: `target=powerpc64{{.*}}`, `target=mips{{.*}}`. The runtime dependency is the matching compiler-rt builtin symbol in `%librt` plus the lit `%run` execution substitution.

## Integration Points
Integrated as a standalone executable in the compiler-rt builtins Unit suite. It exercises the exported ABI symbol `__divxc3` from the built runtime library rather than including implementation code, so failures can indicate implementation defects, missing library exports, wrong target feature detection, or ABI-mismatched entry points.

## Risks
Risk areas include complex zero/nonzero/inf/NaN classification, ordinary finite relative-error checks, component NaN propagation, and libm classification behavior. Exact bit-pattern comparisons make these tests sensitive to floating-point format, long-double mode, NaN payload rules, target support for `int128`/complex/VFP/x87 features, and undefined or implementation-defined C behavior near signed overflow boundaries.

## Test/Build Signals
Run command(s): `%clang_builtins %s %librt -lm -o %t && %run %t`. Feature requirements: `librt_has_divxc3`, `x86-target-arch`, `c99-complex`. Unsupported filters: `target=powerpc64{{.*}}`, `target=mips{{.*}}`. Approximate explicit helper call sites: 2.
