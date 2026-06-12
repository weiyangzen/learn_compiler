# Research: sources/llvm-project/flang/include/flang/Runtime/freestanding-tools.h

## Purpose
Provides runtime-local replacements or imports for common C/C++ library primitives so the runtime can build in freestanding, CUDA device, and OpenMP offload contexts with reduced standard library dependence.

## Important APIs/Data Structures
- Conditional unsupported/use-builtin macros for `fill_n`, `memset`, `memcpy`, `memmove`, `strlen`, `memcmp`, `realloc`, `memchr`, `strcpy`, `strcmp`, `toupper`, and abort.
- Runtime namespace wrappers/imports for those functions.
- Function pointer aliases `MemmoveFct` and `MemcpyFct`.
- Device wrappers `MemmoveWrapper` and `MemcpyWrapper` under `RT_DEVICE_COMPILATION`.

## Control Flow
Preprocessor checks select standard imports, compiler builtins, or inline fallback loops. `memmove` fallback handles overlap directionally; `memcpy` assumes non-overlap; string/memory fallbacks implement simple byte iteration.

## Dependencies
Includes API attributes, `c-or-cpp.h`, `<algorithm>`, `<cctype>`, `<cstdlib>`, and `<cstring>`.

## Integration Points
Used by allocation, pointer, assignment, and other runtime headers that need memory operations in host and device builds. The function pointer aliases are part of public runtime signatures for copy/move behavior.

## Risks
Fallback implementations must preserve standard semantics where callers depend on them. The unsupported `realloc` fallback returns null, so callers must be prepared. Device/offload macro combinations can silently change implementation choices. `strlen(nullptr)` fallback returns zero, which differs from standard undefined behavior but may be intentionally relied upon.

## Test/Build Signals
Build matrix should cover normal host, CUDA device, and OpenMP offload configurations. Unit tests should exercise overlapping `memmove`, `memcpy`, null/empty strings, comparison ordering, `toupper`, and failure behavior when `realloc` is unsupported.
