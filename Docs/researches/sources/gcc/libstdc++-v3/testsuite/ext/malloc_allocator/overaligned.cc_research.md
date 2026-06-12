# Research: sources/gcc/libstdc++-v3/testsuite/ext/malloc_allocator/overaligned.cc

## Purpose
- This runtime test targets software; you can redistribute it and/or modify it under the any later version. This library is distributed in the hope that it will be useful, in the libstdc++ testsuite. The file probes allocator contracts such as allocation limits, null deallocation, alignment, construction hooks, or pool lifetime behavior.

## Important APIs/Data Structures
- Primary headers: `<ext/malloc_allocator.h>`, `<cstddef>`, `<cstdint>`.
- Key APIs exercised: `__gnu_cxx::malloc_allocator`, `ext/malloc_allocator.h`.
- Local data structures/types declared in the file: `X`.

## Control Flow
- Execution is organized around helper routines `test01`.
- `main` acts as the test entry point and dispatches those helpers in sequence.
- Observed validation points: 4 `VERIFY` assertions.
- Exception-sensitive paths are explicit in the body (`try`: 2, `catch`: 2).

## Dependencies
- Direct includes: `<ext/malloc_allocator.h>`, `<cstddef>`, `<cstdint>`, `<testsuite_hooks.h>`.
- DejaGNU signals: `// { dg-options "-faligned-new" }`; `// { dg-do run { target c++11 } }`; `// { dg-require-cstdint "" }`.

## Integration Points
- The file integrates with the libstdc++ testsuite assertion harness through `testsuite_hooks.h` and its `VERIFY` macro.
- The translation unit exercises allocator extension classes that integrate with containers, global allocation operators, and in some cases pool or thread-local policies.

## Risks
- Allocator tests are sensitive to ABI details, alignment guarantees, pool lifetime rules, and exception configuration; environment or target-specific behavior can mask regressions.
- Exception behavior is part of the contract here, so builds that disable or alter exception machinery can change coverage materially.

## Test/Build Signals
- Execution mode inferred from directives/source: `runtime`.
- Validation density: 4 `VERIFY` checks.
- Build constraints and expected harness behavior: `// { dg-options "-faligned-new" }`; `// { dg-require-cstdint "" }`.
