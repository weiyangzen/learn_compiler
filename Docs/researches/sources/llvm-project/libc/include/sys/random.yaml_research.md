# Research: sources/llvm-project/libc/include/sys/random.yaml

## Purpose
`sources/llvm-project/libc/include/sys/random.yaml` is the YAML contract for generating LLVM libc's `sys/random.h` public header. It records standards coverage (`linux`) and declares 1 macros, 2 types, 0 enums, 0 objects, and 2 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `GRND_RANDOM`, types `ssize_t`, `size_t`, objects none declared locally, and functions `getrandom`, `getentropy`. Representative function signatures in the spec are `getrandom` -> `ssize_t` with 3 argument(s); `getentropy` -> `int` with 2 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `sys-random-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `sys/random.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `sys/random.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
