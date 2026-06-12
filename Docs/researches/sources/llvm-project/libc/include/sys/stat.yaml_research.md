# Research: sources/llvm-project/libc/include/sys/stat.yaml

## Purpose
`sources/llvm-project/libc/include/sys/stat.yaml` is the YAML contract for generating LLVM libc's `sys/stat.h` public header. It records standards coverage (`posix`) and declares 1 macros, 12 types, 0 enums, 0 objects, and 9 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `S_IFMT`, types `blkcnt_t`, `blksize_t`, `off_t`, `struct_timeval`, `gid_t`, `struct_stat`, `uid_t`, `nlink_t`, `dev_t`, `struct_timespec`, and 2 more, objects none declared locally, and functions `chmod`, `fchmod`, `fchmodat`, `fstat`, `lstat`, `mkdir`, `mkdirat`, `stat`, `utimensat`. Representative function signatures in the spec are `chmod` -> `int` with 2 argument(s); `fchmod` -> `int` with 2 argument(s); `fchmodat` -> `int` with 4 argument(s); `fstat` -> `int` with 2 argument(s); `lstat` -> `int` with 2 argument(s); `mkdir` -> `int` with 2 argument(s); `mkdirat` -> `int` with 3 argument(s); `stat` -> `int` with 2 argument(s); `utimensat` -> `int` with 4 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `sys-stat-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `sys/stat.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `sys/stat.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
