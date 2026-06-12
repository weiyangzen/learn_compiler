# Research: sources/llvm-project/libc/include/sys/epoll.yaml

## Purpose
`sources/llvm-project/libc/include/sys/epoll.yaml` is the YAML contract for generating LLVM libc's `sys/epoll.h` public header. It records standards coverage (`linux`) and declares 1 macros, 4 types, 0 enums, 0 objects, and 6 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `EPOLLIN`, types `struct_epoll_event`, `struct_epoll_data`, `sigset_t`, `struct_timespec`, objects none declared locally, and functions `epoll_create`, `epoll_create1`, `epoll_ctl`, `epoll_pwait`, `epoll_pwait2`, `epoll_wait`. Representative function signatures in the spec are `epoll_create` -> `int` with 1 argument(s); `epoll_create1` -> `int` with 1 argument(s); `epoll_ctl` -> `int` with 4 argument(s); `epoll_pwait` -> `int` with 5 argument(s); `epoll_pwait2` -> `int` with 5 argument(s); `epoll_wait` -> `int` with 4 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `sys-epoll-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `sys/epoll.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `sys/epoll.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
