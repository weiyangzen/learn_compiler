# Research: sources/llvm-project/libc/include/strings.yaml

## Purpose
`sources/llvm-project/libc/include/strings.yaml` is the YAML contract for generating LLVM libc's `strings.h` public header. It records standards coverage (`bsd`, `posix`) and declares 0 macros, 2 types, 0 enums, 0 objects, and 12 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros none declared locally, types `size_t`, `locale_t`, objects none declared locally, and functions `bcmp`, `bcopy`, `bzero`, `ffs`, `ffsl`, `ffsll`, `index`, `rindex`, `strcasecmp`, `strcasecmp_l`, `strncasecmp`, `strncasecmp_l`. Representative function signatures in the spec are `bcmp` -> `int` with 3 argument(s); `bcopy` -> `void` with 3 argument(s); `bzero` -> `void` with 2 argument(s); `ffs` -> `int` with 1 argument(s); `ffsl` -> `int` with 1 argument(s); `ffsll` -> `int` with 1 argument(s); `index` -> `char *` with 2 argument(s); `rindex` -> `char *` with 2 argument(s); `strcasecmp` -> `int` with 2 argument(s); `strcasecmp_l` -> `int` with 3 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are the libc header-generation schema and any implementation headers selected elsewhere. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `strings.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `strings.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
