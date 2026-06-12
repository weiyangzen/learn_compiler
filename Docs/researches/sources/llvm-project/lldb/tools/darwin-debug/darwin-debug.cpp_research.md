# Research: sources/llvm-project/lldb/tools/darwin-debug/darwin-debug.cpp

## Purpose

`darwin-debug.cpp` implements a Darwin launch helper that connects back to LLDB/debugserver over a Unix socket, reports its PID, and then `posix_spawn`s itself into the requested program with Darwin-specific flags so the inferior starts suspended at entry.

## Important APIs and Data Structures

- `g_long_options` describes options such as `--arch`, `--disable-aslr`, `--no-env`, `--setsid`, `--unix-socket`, `--working-dir`, and `--env`.
- `posix_spawn_for_debug` wraps `posix_spawnattr_init`, Darwin spawn flags, architecture selection via `posix_spawnattr_setbinpref_np`, optional `chdir`, and `posix_spawnp`.
- `main` parses options, connects to an `AF_UNIX` socket, sends `getpid()`, prints launch diagnostics, and delegates to `posix_spawn_for_debug`.
- Darwin flags include `POSIX_SPAWN_START_SUSPENDED`, `POSIX_SPAWN_SETEXEC`, signal mask/default flags, and optional `_POSIX_SPAWN_DISABLE_ASLR`.

## Control Flow

The code is compiled only when `__APPLE__` is defined. `main` parses command-line options, maps known architecture names to Mach CPU types, updates environment variables for `--env`, optionally creates a new session, validates the working directory, and requires both a target program and a Unix socket. It creates and connects a Unix-domain socket, sends the current PID to the launcher, closes the socket, prints the selected command and working directory, then calls `posix_spawn_for_debug`.

`posix_spawn_for_debug` initializes spawn attributes, sets start-suspended and set-exec flags, optionally disables ASLR, configures signal masks/defaults, selects a binary architecture if requested, changes directory if needed, and calls `posix_spawnp`. Because `POSIX_SPAWN_SETEXEC` is used, success replaces the helper process with the inferior.

## Dependencies

The file depends on Darwin-specific spawn extensions, Mach CPU constants, `_NSGetEnviron`, Unix sockets, `getopt_long_only`, POSIX signal APIs, and the caller-created Unix socket. It is built by the Darwin-only CMake file.

## Integration Points

`darwin-debug` is used by LLDB/debugserver launch flows that open a Terminal window or otherwise need a helper to exec the target while stopped at entry. Its Unix-socket PID handshake lets the caller attach bookkeeping to the helper process before it becomes the inferior.

## Risks

This code is intentionally non-portable. The working-directory change affects the helper before exec, and failure paths usually exit the helper directly. The default variable name says ASLR is disabled by default, but the code only sets the disable flag when `--disable-aslr` is provided. Socket path truncation is guarded, but a too-long path can still connect to the wrong truncated name if the caller is inconsistent.

## Test and Build Signals

Build signals include Darwin-only compilation and successful framework packaging. Behavioral signals include correct PID handshake over the Unix socket, architecture selection for supported names, stopped-at-entry launch behavior, environment suppression or injection through `--no-env` and `--env`, and clear failure for missing socket or target arguments.
