# Research: sources/llvm-project/libc/include/wchar.yaml

## Purpose
`sources/llvm-project/libc/include/wchar.yaml` is the YAML contract for generating LLVM libc's `wchar.h` public header. It records standards coverage (`stdc`) and declares 2 macros, 7 types, 0 enums, 0 objects, and 55 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `NULL`, `WEOF`, types `FILE`, `rsize_t`, `size_t`, `struct_tm`, `wint_t`, `wchar_t`, `mbstate_t`, objects none declared locally, and functions `wcslen`, `wcsnlen`, `wctob`, `btowc`, `mbrtowc`, `mbsnrtowcs`, `mbsrtowcs`, `mbsinit`, `mbrlen`, `wmemset`, `wcschr`, `wcsncmp`, `wcscmp`, `wcscoll`, and 41 more. Representative function signatures in the spec are `wcslen` -> `size_t` with 1 argument(s); `wcsnlen` -> `size_t` with 2 argument(s); `wctob` -> `int` with 1 argument(s); `btowc` -> `wint_t` with 1 argument(s); `mbrtowc` -> `size_t` with 4 argument(s); `mbsnrtowcs` -> `size_t` with 5 argument(s); `mbsrtowcs` -> `size_t` with 4 argument(s); `mbsinit` -> `int` with 1 argument(s); `mbrlen` -> `size_t` with 3 argument(s); `wmemset` -> `wchar_t *` with 3 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `null-macro.h`, `wchar-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `wchar.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `wchar.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
