# Research: sources/gcc/libstdc++-v3/testsuite/ext/debug_allocator/check_delete.cc

## Purpose
- This runtime unspecified test targets 2001-11-25 Phil Edwards <pme@gcc.gnu.org> software; you can redistribute it and/or modify it under the any later version. in the libstdc++ testsuite. The file probes allocator contracts such as allocation limits, null deallocation, alignment, construction hooks, or pool lifetime behavior.

## Important APIs/Data Structures
- Primary headers: `<cstdlib>`, `<ext/debug_allocator.h>`, `<ext/malloc_allocator.h>`.
- Key APIs exercised: `ext/debug_allocator.h`, `ext/malloc_allocator.h`.

## Control Flow
- `main` is the entry point and performs the checks directly.

## Dependencies
- Direct includes: `<cstdlib>`, `<ext/debug_allocator.h>`, `<ext/malloc_allocator.h>`, `<replacement_memory_operators.h>`.
- No explicit DejaGNU directives are present in the file; behavior depends on the default harness configuration for this directory.

## Integration Points
- Replacement global `new`/`delete` hooks are part of the test boundary, allowing the file to observe which allocation path the extension allocator chooses.
- The translation unit exercises allocator extension classes that integrate with containers, global allocation operators, and in some cases pool or thread-local policies.

## Risks
- Debug allocator coverage depends on the wrapper surfacing misuse correctly; changes in the underlying allocator or debug policy can alter behavior without changing the source shape.

## Test/Build Signals
- Execution mode inferred from directives/source: `runtime-unspecified`.
