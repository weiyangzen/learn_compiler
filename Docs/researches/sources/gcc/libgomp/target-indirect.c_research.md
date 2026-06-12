# Research: sources/gcc/libgomp/target-indirect.c

## Purpose
This file provides the host-side definition of `GOMP_target_map_indirect_ptr` for configurations where such calls should never be generated. Its purpose is to make accidental use fail immediately and unmistakably.

## Important APIs/Data Structures
- `GOMP_target_map_indirect_ptr(void *ptr)`: the only symbol in the file.
- No persistent data structures are defined.

## Control Flow
- The function body contains only `__builtin_unreachable()`.
- The source comment states the intended contract: host code should never generate calls to this routine.
- Any execution path that reaches it is therefore treated as impossible by the compiler and runtime model.

## Dependencies
- No headers are included in this file.
- It relies on compiler support for `__builtin_unreachable`.

## Integration Points
- Serves as a fallback/guard symbol for the broader target-indirect-pointer mapping mechanism implemented elsewhere for device code or plugin paths.
- Lets host builds satisfy symbol expectations without providing a real host implementation.

## Risks
- If compiler lowering or runtime dispatch erroneously routes host execution here, behavior is undefined because `__builtin_unreachable` tells the compiler the path cannot happen.
- Debugging accidental calls can be difficult because the optimizer may remove surrounding safety assumptions.

## Test/Build Signals
- Successful compilation is the primary signal.
- There are no local tests; the important behavioral signal is that normal host execution never calls this symbol.
- Any crash or miscompile associated with reaching this function would indicate a higher-level lowering/runtime bug rather than a problem in this file's intended contract.
