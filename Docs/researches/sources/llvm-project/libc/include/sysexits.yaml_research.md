# Research: sources/llvm-project/libc/include/sysexits.yaml

## Purpose
`sources/llvm-project/libc/include/sysexits.yaml` is the YAML contract for generating LLVM libc's `sysexits.h` public header. It records standards coverage (`bsd`, `gnu`) and declares 1 macros, 0 types, 0 enums, 0 objects, and 0 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `EX_OK`, types none declared locally, objects none declared locally, and functions none declared locally.

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `sysexits-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `sysexits.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include macro fragment mismatches, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `sysexits.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
