# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/use-after-scope-conversion.cpp

## Purpose
Exercises compiler-generated ASan use-after-scope instrumentation for stack variables whose lifetime ends before a later access, with variants for control flow, temporaries, conversions, captures, loops, and destructors.

## Important APIs/Data Structures
- Local entry points/helpers: `test_a`, `test_b`, `main`.

## Control Flow
The executable dispatches from `main` based on a command-line selector. Each lit `RUN` line invokes one selector under specific ASan options, so one source file covers several isolated crash or non-crash scenarios.
Observed local functions: `test_a`, `test_b`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O0 %s -o %t` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.

## Test/Build Signals
- 3 `RUN` directive(s) describe the build/run matrix.
- 1 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Expected failures: `*`.
- Representative run coverage: `%clangxx_asan -O0 %s -o %t; not %run %t 'A' 2>&1 | FileCheck %s; not %run %t 'B' 2>&1 | FileCheck %s`.
