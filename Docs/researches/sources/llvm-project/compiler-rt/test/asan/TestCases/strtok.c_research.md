# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strtok.c

## Purpose
Exercises the ASan `strtok` interceptor under strict and non-strict string checking, proving that poisoned source and delimiter buffers are detected while valid empty-token behavior remains safe.

## Important APIs/Data Structures
- Included headers/local helpers: `<assert.h>`, `<string.h>`, `<sanitizer/asan_interface.h>`.
- Local entry points/helpers: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `main`.
- Important sanitizer or platform hooks present in the file: `__asan_poison_memory_region`.

## Control Flow
The executable dispatches from `main` based on a command-line selector. Each lit `RUN` line invokes one selector under specific ASan options, so one source file covers several isolated crash or non-crash scenarios.
Observed local functions: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_asan %s -o %t` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.
- The behavior depends on ASan interceptor options; libc differences or missing interception can convert expected crashes into passes.
- Manual poisoning tests rely on exact shadow granularity and poison-history behavior; small allocator or shadow mapping changes can affect diagnostics.

## Test/Build Signals
- 18 `RUN` directive(s) describe the build/run matrix.
- 5 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Representative run coverage: `%clang_asan %s -o %t; %env_asan_opts=strict_string_checks=true not %run %t test1 2>&1 |; FileCheck %s --check-prefix=CHECK1`.
