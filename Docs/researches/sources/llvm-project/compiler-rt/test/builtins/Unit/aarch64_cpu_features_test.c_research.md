# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/aarch64_cpu_features_test.c

## Purpose
Checks AArch64 CPU feature detection support in compiler-rt builtins by compiling and running a small feature-query executable.

## Important APIs/Data Structures
- Local entry points/helpers: `main`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `main`.

## Dependencies
- Builtins tests depend on `%clang_builtins`, `%librt`, `%run`, compiler-rt builtin headers such as `int_lib.h`/`fp_test.h` when included, and target features emitted by the builtins CMake/lit configuration.
- Required lit features: `aarch64-target-arch`, `native-run`, `librt_has_aarch64`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_builtins %s %librt -o %t && %run %t` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Target-specific ABI/platform assumptions mean host-only edits may pass locally while failing on the intended architecture or OS.

## Test/Build Signals
- 1 `RUN` directive(s) describe the build/run matrix.
- Requires: `aarch64-target-arch`, `native-run`, `librt_has_aarch64`.
- Representative run coverage: `%clang_builtins %s %librt -o %t && %run %t`.
