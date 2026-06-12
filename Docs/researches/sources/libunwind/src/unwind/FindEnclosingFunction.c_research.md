# Research: sources/libunwind/src/unwind/FindEnclosingFunction.c

## Purpose
This file implements the public GCC `_Unwind_*` entry point `_Unwind_FindEnclosingFunction` or a closely related helper, bridging language-level exception APIs onto libunwind cursors.

## Important APIs/Data Structures
Exports/labels: `_Unwind_FindEnclosingFunction`. Direct includes: `unwind-internal.h`. Core unwind structures: `unw_proc_info_t`.

## Control Flow
The control path is thin and API-facing: it validates or initializes unwind state, forwards work into libunwind primitives, and returns the ABI-mandated status code or value.

## Dependencies
Source-level dependencies are `unwind-internal.h`. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `_Unwind_FindEnclosingFunction`. The file exposes alias symbols so GCC/libgcc-compatible names resolve to the same implementation. Exception-handling integration happens through per-frame procedure info and personality handlers.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
Alias definitions indicate symbol-level compatibility is part of the expected build result.
