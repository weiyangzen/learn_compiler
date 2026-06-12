# Research: sources/gcc/libstdc++-v3/testsuite/ext/bitmap_allocator/check_delete.cc

## Purpose
- This runtime unspecified test targets software; you can redistribute it and/or modify it under the any later version. This library is distributed in the hope that it will be useful, in the libstdc++ testsuite. The file probes allocator contracts such as allocation limits, null deallocation, alignment, construction hooks, or pool lifetime behavior.

## Important APIs/Data Structures
- Primary headers: `<cstdlib>`, `<ext/bitmap_allocator.h>`.
- Key APIs exercised: `__gnu_cxx::bitmap_allocator`, `ext/bitmap_allocator.h`.

## Control Flow
- `main` is the entry point and performs the checks directly.

## Dependencies
- Direct includes: `<cstdlib>`, `<ext/bitmap_allocator.h>`, `<replacement_memory_operators.h>`.
- DejaGNU signals: `// { dg-options "-fno-allocation-dce" }`.

## Integration Points
- Replacement global `new`/`delete` hooks are part of the test boundary, allowing the file to observe which allocation path the extension allocator chooses.
- The translation unit exercises allocator extension classes that integrate with containers, global allocation operators, and in some cases pool or thread-local policies.

## Risks
- Allocator tests are sensitive to ABI details, alignment guarantees, pool lifetime rules, and exception configuration; environment or target-specific behavior can mask regressions.

## Test/Build Signals
- Execution mode inferred from directives/source: `runtime-unspecified`.
- Build constraints and expected harness behavior: `// { dg-options "-fno-allocation-dce" }`.
