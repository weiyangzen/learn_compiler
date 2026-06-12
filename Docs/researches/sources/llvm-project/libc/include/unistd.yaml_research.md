# Research: sources/llvm-project/libc/include/unistd.yaml

## Purpose
`sources/llvm-project/libc/include/unistd.yaml` is the YAML contract for generating LLVM libc's `unistd.h` public header. It records standards coverage (`posix`) and declares 10 macros, 9 types, 0 enums, 5 objects, and 53 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `SEEK_SET`, `SEEK_CUR`, `SEEK_END`, `STDIN_FILENO`, `STDOUT_FILENO`, `STDERR_FILENO`, `_SC_PAGESIZE`, `_SC_PAGE_SIZE`, `_SC_NPROCESSORS_CONF`, `_SC_NPROCESSORS_ONLN`, types `uid_t`, `gid_t`, `ssize_t`, `size_t`, `pid_t`, `off_t`, `__getoptargv_t`, `__exec_envp_t`, `__exec_argv_t`, objects `environ`, `optarg`, `optind`, `opterr`, `optopt`, and functions `__llvm_libc_syscall`, `_exit`, `alarm`, `access`, `chdir`, `chown`, `close`, `dup`, `dup2`, `dup3`, `execv`, `execve`, `faccessat`, `fchdir`, and 39 more. Representative function signatures in the spec are `__llvm_libc_syscall` -> `long` with 7 argument(s); `_exit` -> `_Noreturn void` with 1 argument(s); `alarm` -> `unsigned int` with 1 argument(s); `access` -> `int` with 2 argument(s); `chdir` -> `int` with 1 argument(s); `chown` -> `int` with 3 argument(s); `close` -> `int` with 1 argument(s); `dup` -> `int` with 1 argument(s); `dup2` -> `int` with 2 argument(s); `dup3` -> `int` with 3 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `file-seek-macros.h`, `unistd-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `unistd.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `unistd.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
