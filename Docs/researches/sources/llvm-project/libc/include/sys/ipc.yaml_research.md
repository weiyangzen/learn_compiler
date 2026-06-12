# Research: sources/llvm-project/libc/include/sys/ipc.yaml

## Purpose
`sources/llvm-project/libc/include/sys/ipc.yaml` is the YAML contract for generating LLVM libc's `sys/ipc.h` public header. It records standards coverage (`posix`, `linux`) and declares 8 macros, 5 types, 0 enums, 0 objects, and 1 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `IPC_PRIVATE`, `IPC_CREAT`, `IPC_EXCL`, `IPC_NOWAIT`, `IPC_RMID`, `IPC_SET`, `IPC_STAT`, `IPC_INFO`, types `key_t`, `uid_t`, `gid_t`, `mode_t`, `struct_ipc_perm`, objects none declared locally, and functions `ftok`. Representative function signatures in the spec are `ftok` -> `key_t` with 2 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `sys-ipc-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `sys/ipc.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `sys/ipc.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
