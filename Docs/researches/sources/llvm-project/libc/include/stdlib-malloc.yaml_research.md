# Research: sources/llvm-project/libc/include/stdlib-malloc.yaml

## Purpose
`sources/llvm-project/libc/include/stdlib-malloc.yaml` is the YAML contract for generating LLVM libc's `stdlib-malloc.yaml` public header. It records standards coverage (not specified in this spec) and declares 0 macros, 0 types, 0 enums, 0 objects, and 10 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros none declared locally, types none declared locally, objects none declared locally, and functions `aligned_alloc`, `calloc`, `free`, `free_aligned_sized`, `free_sized`, `malloc`, `memalign`, `realloc`, `reallocarray`, `valloc`. Representative function signatures in the spec are `aligned_alloc` -> `void *` with 2 argument(s); `calloc` -> `void *` with 2 argument(s); `free` -> `void` with 1 argument(s); `free_aligned_sized` -> `void` with 3 argument(s); `free_sized` -> `void` with 2 argument(s); `malloc` -> `void *` with 1 argument(s); `memalign` -> `void *` with 2 argument(s); `realloc` -> `void *` with 2 argument(s); `reallocarray` -> `void *` with 3 argument(s); `valloc` -> `void *` with 1 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are the libc header-generation schema and any implementation headers selected elsewhere. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `stdlib-malloc.yaml`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `stdlib-malloc.yaml` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
