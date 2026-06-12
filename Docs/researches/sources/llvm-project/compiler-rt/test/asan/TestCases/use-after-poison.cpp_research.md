# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/use-after-poison.cpp

## Purpose
Uses ASan poisoning APIs to validate use-after-poison reports, including poison-history attribution and partial-granule edge cases.

## Important APIs/Data Structures
- Included headers/local helpers: `<stdlib.h>`.
- External/runtime APIs declared or called prominently include `extern "C" void __asan_poison_memory_region(void *, size_t);`.
- Local entry points/helpers: `main`.
- Important sanitizer or platform hooks present in the file: `__asan_poison_memory_region`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.
- Manual poisoning tests rely on exact shadow granularity and poison-history behavior; small allocator or shadow mapping changes can affect diagnostics.

## Test/Build Signals
- 2 `RUN` directive(s) describe the build/run matrix.
- 2 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Representative run coverage: `%clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s; %env_asan_opts=allow_user_poisoning=0 %run %t`.
