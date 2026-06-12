# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/use-after-poison-history-size.cpp

## Purpose
Uses ASan poisoning APIs to validate use-after-poison reports, including poison-history attribution and partial-granule edge cases.

## Important APIs/Data Structures
- Included headers/local helpers: `<stdio.h>`, `<stdlib.h>`.
- External/runtime APIs declared or called prominently include `extern "C" void __asan_poison_memory_region(void *, size_t);`, `extern "C" void __asan_unpoison_memory_region(void *, size_t);`.
- Local entry points/helpers: `honey_ive_poisoned_the_memory`, `foo`, `main`.
- Important sanitizer or platform hooks present in the file: `__asan_poison_memory_region`, `__asan_unpoison_memory_region`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `honey_ive_poisoned_the_memory`, `foo`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Required lit features: `linux`.
- Unsupported or excluded configurations: `android`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000 not %run %t       2>&1 | FileCheck %s --check-prefixes=CHECK-ACDE,CHECK-ABC,CHECK-AC,CHECK-A` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.
- Manual poisoning tests rely on exact shadow granularity and poison-history behavior; small allocator or shadow mapping changes can affect diagnostics.

## Test/Build Signals
- 6 `RUN` directive(s) describe the build/run matrix.
- 15 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Requires: `linux`.
- Unsupported: `android`.
- Representative run coverage: `%clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000 not %run %t       2>&1 | FileCheck %s --check-prefixes=CHECK-ACDE,CHECK-ABC,CHECK-AC,CHECK-A; %clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000     %run %t 20    2>&1 | FileCheck %s --check-prefixes=CHECK-ABC,CHECK-B,CHECK-BDE; %clangxx_asan -O0 %s -o %t && env ASAN_OPTIONS=poison_history_size=1000 not %run %t 30 30 2>&1 | FileCheck %s --check-prefixes=CHECK-ACDE,CHECK-ABC,CHECK-AC,CHECK-C`...`
