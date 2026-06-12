# Research: sources/llvm-project/libc/include/threads.yaml

## Purpose
`sources/llvm-project/libc/include/threads.yaml` is the YAML contract for generating LLVM libc's `threads.h` public header. It records standards coverage (`stdc`) and declares 1 macros, 9 types, 8 enums, 0 objects, and 22 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `ONCE_FLAG_INIT`, types `once_flag`, `__call_once_func_t`, `cnd_t`, `mtx_t`, `thrd_start_t`, `thrd_t`, `tss_t`, `tss_dtor_t`, `struct_timespec`, objects none declared locally, and functions `call_once`, `cnd_broadcast`, `cnd_destroy`, `cnd_init`, `cnd_signal`, `cnd_timedwait`, `cnd_wait`, `mtx_destroy`, `mtx_init`, `mtx_lock`, `mtx_trylock`, `mtx_unlock`, `thrd_create`, `thrd_current`, and 8 more. Representative function signatures in the spec are `call_once` -> `void` with 2 argument(s); `cnd_broadcast` -> `int` with 1 argument(s); `cnd_destroy` -> `void` with 1 argument(s); `cnd_init` -> `int` with 1 argument(s); `cnd_signal` -> `int` with 1 argument(s); `cnd_timedwait` -> `int` with 3 argument(s); `cnd_wait` -> `int` with 2 argument(s); `mtx_destroy` -> `void` with 1 argument(s); `mtx_init` -> `int` with 2 argument(s); `mtx_lock` -> `int` with 1 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are the libc header-generation schema and any implementation headers selected elsewhere. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `threads.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `threads.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
