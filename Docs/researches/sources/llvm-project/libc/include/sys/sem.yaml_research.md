# Research: sources/llvm-project/libc/include/sys/sem.yaml

## Purpose
`sources/llvm-project/libc/include/sys/sem.yaml` is the YAML contract for generating LLVM libc's `sys/sem.h` public header. It records standards coverage (`posix`, `linux`) and declares 11 macros, 6 types, 0 enums, 0 objects, and 3 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `SEM_UNDO`, `GETNCNT`, `GETPID`, `GETVAL`, `GETALL`, `GETZCNT`, `SETVAL`, `SETALL`, `SEM_STAT`, `SEM_INFO`, and 1 more, types `key_t`, `size_t`, `struct_ipc_perm`, `struct_semid_ds`, `struct_sembuf`, `struct_seminfo`, objects none declared locally, and functions `semctl`, `semget`, `semop`. Representative function signatures in the spec are `semctl` -> `int` with 4 argument(s); `semget` -> `int` with 3 argument(s); `semop` -> `int` with 3 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `sys-sem-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `sys/sem.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `sys/sem.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
