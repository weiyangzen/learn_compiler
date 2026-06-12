# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/use-after-scope-types.cpp

## Purpose
Exercises compiler-generated ASan use-after-scope instrumentation for stack variables whose lifetime ends before a later access, with variants for control flow, temporaries, conversions, captures, loops, and destructors.

## Important APIs/Data Structures
- Included headers/local helpers: `"defines.h"`, `<stdlib.h>`, `<string>`, `<vector>`.
- Local entry points/helpers: `Store`, `Access`, `main`.

## Control Flow
The executable dispatches from `main` based on a command-line selector. Each lit `RUN` line invokes one selector under specific ASan options, so one source file covers several isolated crash or non-crash scenarios.
Observed local functions: `Store`, `Access`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O0 %s -o %t` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.

## Test/Build Signals
- 12 `RUN` directive(s) describe the build/run matrix.
- 3 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Representative run coverage: `%clangxx_asan -O0 %s -o %t; not %run %t 0 2>&1 | FileCheck %s; not %run %t 1 2>&1 | FileCheck %s`.
