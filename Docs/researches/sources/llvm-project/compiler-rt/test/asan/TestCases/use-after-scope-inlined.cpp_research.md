# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/use-after-scope-inlined.cpp

## Purpose
Exercises compiler-generated ASan use-after-scope instrumentation for stack variables whose lifetime ends before a later access, with variants for control flow, temporaries, conversions, captures, loops, and destructors.

## Important APIs/Data Structures
- Included headers/local helpers: `"defines.h"`.
- Local entry points/helpers: `inlined`, `main`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `inlined`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.

## Test/Build Signals
- 1 `RUN` directive(s) describe the build/run matrix.
- 8 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Expected failures: `msvc`.
- Representative run coverage: `%clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`.
