# Research: sources/gcc/libiberty/pex-win32.c

## Purpose
This file implements the Win32 backend for libiberty’s `pex` subsystem. It translates the shared pipeline abstraction onto Windows descriptors, `CreateProcess`, Windows handle inheritance rules, PATH searching, command-line quoting, optional response-file fallback, and process waiting.

## Important APIs/data structures
- `funcs` exports the Win32 `pex_funcs` table.
- `pex_win32_open_read`, `pex_win32_open_write`, `pex_win32_close`, `pex_win32_pipe`, `pex_win32_fdopenr`, and `pex_win32_fdopenw` wrap CRT descriptor APIs and handle inheritance control.
- `argv_to_cmdline`, `find_executable`, and `env_compare` convert argv/env into Windows process-launch formats.
- `win32_spawn` performs the main `CreateProcess` launch; `spawn_script` emulates Unix shebang execution when the target is a script.
- `pex_win32_exec_child` and `pex_win32_wait` implement launch and wait semantics for the common layer.

## Control flow
The backend duplicates descriptors to make inheritable handles, chooses `CREATE_NO_WINDOW` based on console availability and Windows version, fills a `STARTUPINFO` with redirected standard handles, and first tries `win32_spawn`. If that fails, it attempts `spawn_script` by reading a `#!` line and prepending the interpreter. `win32_spawn` may also switch to a temporary response file when the generated command line would exceed the 32k `CreateProcess` limit. Waiting blocks with `WaitForSingleObject`, reads the exit code with `GetExitCodeProcess`, and maps the CRT’s special `3` code to `SIGABRT`.

## Dependencies
It depends on `pex-common.h`, Windows headers and APIs, CRT descriptor/process functions, registry APIs in the MSYS/MinGW support path, `writeargv`, `make_temp_file`, `concat`, `stpcpy`, and standard allocation/string helpers.

## Integration points
This backend plugs into `pex-common.c` for native Windows builds. It also contains optional MinGW/MSYS integration for locating interpreter paths and installation roots when script execution is needed.

## Risks
Windows quoting and environment-block rules are notoriously tricky, and the file carries a substantial amount of custom logic to satisfy them. Response-file fallback changes observable child argv semantics. Handle inheritance mistakes can deadlock or leak descriptors. The wait path cannot reconstruct full Unix signal semantics from CRT status codes.

## Test/build signals
There is a small `#ifdef MAIN` harness that prints the result of `pex_win32_exec_child`, which is a useful ad hoc build probe. The rest of the file is strongly shaped by platform feature macros such as `USE_MINGW_MSYS`, indicating that build configuration materially changes runtime behavior.
