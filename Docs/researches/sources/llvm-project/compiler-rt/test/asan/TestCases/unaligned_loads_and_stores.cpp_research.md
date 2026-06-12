# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/unaligned_loads_and_stores.cpp

## Purpose
Covers ASan interface helpers for unaligned loads and stores of multiple widths, ensuring accesses crossing heap allocation boundaries are diagnosed at the correct source locations.

## Important APIs/Data Structures
- Included headers/local helpers: `<sanitizer/asan_interface.h>`, `<stdlib.h>`, `<string.h>`.
- Local entry points/helpers: `main`.
- Important sanitizer or platform hooks present in the file: `__sanitizer_unaligned_load16`, `__sanitizer_unaligned_load32`, `__sanitizer_unaligned_load64`, `__sanitizer_unaligned_store16`, `__sanitizer_unaligned_store32`, `__sanitizer_unaligned_store64`.

## Control Flow
The executable dispatches from `main` based on a command-line selector. Each lit `RUN` line invokes one selector under specific ASan options, so one source file covers several isolated crash or non-crash scenarios.
Observed local functions: `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O0 %s -o %t` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.

## Test/Build Signals
- 11 `RUN` directive(s) describe the build/run matrix.
- 14 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Representative run coverage: `%clangxx_asan -O0 %s -o %t; not %run %t A 2>&1 | FileCheck --check-prefix=CHECK-A %s; not %run %t B 2>&1 | FileCheck --check-prefix=CHECK-B %s`.
