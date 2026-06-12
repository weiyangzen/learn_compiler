# Research: sources/llvm-project/libc/include/sys/wait.yaml

## Purpose
`sources/llvm-project/libc/include/sys/wait.yaml` is the YAML contract for generating LLVM libc's `sys/wait.h` public header. It records standards coverage (`posix`) and declares 1 macros, 3 types, 0 enums, 0 objects, and 3 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `WCOREDUMP`, types `siginfo_t`, `struct_rusage`, `pid_t`, objects none declared locally, and functions `wait`, `wait4`, `waitpid`. Representative function signatures in the spec are `wait` -> `pid_t` with 1 argument(s); `wait4` -> `pid_t` with 4 argument(s); `waitpid` -> `pid_t` with 3 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `sys-wait-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `sys/wait.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `sys/wait.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
