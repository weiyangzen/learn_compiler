# Research: sources/llvm-project/libc/include/time.yaml

## Purpose
`sources/llvm-project/libc/include/time.yaml` is the YAML contract for generating LLVM libc's `time.h` public header. It records standards coverage (`stdc`) and declares 2 macros, 10 types, 0 enums, 0 objects, and 19 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `NULL`, `CLOCKS_PER_SEC`, types `struct_timeval`, `clockid_t`, `errno_t`, `struct_timespec`, `struct_tm`, `time_t`, `clock_t`, `rsize_t`, `size_t`, `locale_t`, objects none declared locally, and functions `asctime`, `asctime_r`, `ctime`, `ctime_r`, `localtime`, `localtime_r`, `clock`, `clock_gettime`, `clock_settime`, `difftime`, `gettimeofday`, `gmtime`, `gmtime_r`, `mktime`, and 5 more. Representative function signatures in the spec are `asctime` -> `char *` with 1 argument(s); `asctime_r` -> `char *` with 2 argument(s); `ctime` -> `char *` with 1 argument(s); `ctime_r` -> `char *` with 2 argument(s); `localtime` -> `struct tm *` with 1 argument(s); `localtime_r` -> `struct tm *` with 2 argument(s); `clock` -> `clock_t` with 1 argument(s); `clock_gettime` -> `int` with 2 argument(s); `clock_settime` -> `int` with 2 argument(s); `difftime` -> `double` with 2 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `null-macro.h`, `time-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `time.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `time.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
