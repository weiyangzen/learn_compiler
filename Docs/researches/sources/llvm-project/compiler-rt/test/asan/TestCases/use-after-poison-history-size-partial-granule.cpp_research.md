# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/use-after-poison-history-size-partial-granule.cpp

## Purpose
Uses ASan poisoning APIs to validate use-after-poison reports, including poison-history attribution and partial-granule edge cases.

## Important APIs/Data Structures
- Included headers/local helpers: `<cassert>`, `<stdio.h>`, `<stdlib.h>`, `<sanitizer/asan_interface.h>`.
- Local entry points/helpers: `honey_ive_poisoned_the_memory`, `foo`, `main`.
- Important sanitizer or platform hooks present in the file: `__asan_poison_memory_region`.

## Control Flow
The executable dispatches from `main` based on a command-line selector. Each lit `RUN` line invokes one selector under specific ASan options, so one source file covers several isolated crash or non-crash scenarios.
Observed local functions: `honey_ive_poisoned_the_memory`, `foo`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Required lit features: `linux`.
- Unsupported or excluded configurations: `android`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000 not %run %t 10 20 10 2>&1 | FileCheck %s --check-prefixes=CHECK,POISON` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.
- Manual poisoning tests rely on exact shadow granularity and poison-history behavior; small allocator or shadow mapping changes can affect diagnostics.

## Test/Build Signals
- 3 `RUN` directive(s) describe the build/run matrix.
- 5 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Requires: `linux`.
- Unsupported: `android`.
- Representative run coverage: `%clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000 not %run %t 10 20 10 2>&1 | FileCheck %s --check-prefixes=CHECK,POISON; %clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000 not %run %t 10 20 20 2>&1 | FileCheck %s --check-prefixes=CHECK,POISON; %clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000 not %run %t 10 6 11  2>&1 | FileCheck %s --check-prefixes=CHECK,UNKNOWN`...`
