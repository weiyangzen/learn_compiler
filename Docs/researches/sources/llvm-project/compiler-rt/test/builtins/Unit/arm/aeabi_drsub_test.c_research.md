# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_drsub_test.c

## Purpose
Tests ARM EABI double reverse-subtract helper `__aeabi_drsub` against expected arithmetic results.

## Important APIs/Data Structures
- Included headers/local helpers: `<stdio.h>`, `<stdlib.h>`, `<math.h>`.
- External/runtime APIs declared or called prominently include `extern __attribute__((pcs("aapcs"))) double __aeabi_drsub(double a, double b);`.
- Local entry points/helpers: `test__aeabi_drsub`, `main`.

## Control Flow
The `main` function runs a sequence of helper calls with fixed operands and expected results. Each helper returns nonzero on mismatch, causing immediate test failure; target guards print `skipped` when the ABI is unavailable.
Observed local functions: `test__aeabi_drsub`, `main`.

## Dependencies
- Builtins tests depend on `%clang_builtins`, `%librt`, `%run`, compiler-rt builtin headers such as `int_lib.h`/`fp_test.h` when included, and target features emitted by the builtins CMake/lit configuration.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Required lit features: `arm-target-arch || armv6m-target-arch`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_builtins %s %librt -o %t && %run %t` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Target-specific ABI/platform assumptions mean host-only edits may pass locally while failing on the intended architecture or OS.
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.

## Test/Build Signals
- 1 `RUN` directive(s) describe the build/run matrix.
- Requires: `arm-target-arch || armv6m-target-arch`.
- Representative run coverage: `%clang_builtins %s %librt -o %t && %run %t`.
