# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/absvdi2_test.c

## Purpose
Tests signed absolute-value-with-overflow compiler-rt builtins for the integer width named in the file, covering normal values and overflow boundary cases.

## Important APIs/Data Structures
- Included headers/local helpers: `"int_lib.h"`, `<stdio.h>`, `<stdlib.h>`.
- External/runtime APIs declared or called prominently include `COMPILER_RT_ABI di_int __absvdi2(di_int a);`.
- Local entry points/helpers: `test__absvdi2`, `main`.

## Control Flow
The `main` function runs a sequence of helper calls with fixed operands and expected results. Each helper returns nonzero on mismatch, causing immediate test failure; target guards print `skipped` when the ABI is unavailable.
Observed local functions: `test__absvdi2`, `main`.

## Dependencies
- Builtins tests depend on `%clang_builtins`, `%librt`, `%run`, compiler-rt builtin headers such as `int_lib.h`/`fp_test.h` when included, and target features emitted by the builtins CMake/lit configuration.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Required lit features: `librt_has_absvdi2`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_builtins %s %librt -o %t && %run %t` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.

## Test/Build Signals
- 1 `RUN` directive(s) describe the build/run matrix.
- Requires: `librt_has_absvdi2`.
- Representative run coverage: `%clang_builtins %s %librt -o %t && %run %t`.
