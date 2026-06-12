# Research: sources/gcc/libstdc++-v3/testsuite/ext/malloc_allocator/sanity.cc

## Purpose
- This runtime test targets software; you can redistribute it and/or modify it under the any later version. This library is distributed in the hope that it will be useful, in the libstdc++ testsuite. The file probes allocator contracts such as allocation limits, null deallocation, alignment, construction hooks, or pool lifetime behavior.

## Important APIs/Data Structures
- Primary headers: `<map>`, `<vector>`, `<ext/malloc_allocator.h>`.
- Key APIs exercised: `__gnu_cxx::malloc_allocator`, `ext/malloc_allocator.h`.

## Control Flow
- `main` is the entry point and performs the checks directly.

## Dependencies
- Direct includes: `<map>`, `<vector>`, `<ext/malloc_allocator.h>`.
- DejaGNU signals: `// { dg-do run { target c++11 } }`.

## Integration Points
- The translation unit exercises allocator extension classes that integrate with containers, global allocation operators, and in some cases pool or thread-local policies.

## Risks
- Allocator tests are sensitive to ABI details, alignment guarantees, pool lifetime rules, and exception configuration; environment or target-specific behavior can mask regressions.

## Test/Build Signals
- Execution mode inferred from directives/source: `runtime`.
