# Research: sources/llvm-project/libc/include/string.yaml

## Purpose
`sources/llvm-project/libc/include/string.yaml` is the YAML contract for generating LLVM libc's `string.h` public header. It records standards coverage (`stdc`) and declares 2 macros, 4 types, 0 enums, 0 objects, and 43 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `NULL`, `LIBC_HAS_ANNEX_K`, types `errno_t`, `locale_t`, `rsize_t`, `size_t`, objects none declared locally, and functions `memccpy`, `memchr`, `memcmp`, `memcpy`, `memmem`, `memmove`, `mempcpy`, `memrchr`, `memset`, `memset_explicit`, `stpcpy`, `stpncpy`, `strcasestr`, `strcat`, and 29 more. Representative function signatures in the spec are `memccpy` -> `void *` with 4 argument(s); `memchr` -> `void *` with 3 argument(s); `memcmp` -> `int` with 3 argument(s); `memcpy` -> `void *` with 3 argument(s); `memmem` -> `void *` with 4 argument(s); `memmove` -> `void *` with 3 argument(s); `mempcpy` -> `void *` with 3 argument(s); `memrchr` -> `void *` with 3 argument(s); `memset` -> `void *` with 3 argument(s); `memset_explicit` -> `void *` with 3 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `annex-k-macros.h`, `null-macro.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `string.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `string.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
