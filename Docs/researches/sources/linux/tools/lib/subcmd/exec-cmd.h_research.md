# Research: sources/linux/tools/lib/subcmd/exec-cmd.h

## Purpose
Declares the subcommand execution/path-management API.

## Important APIs/Data Structures
Declares initialization, exec-path setters/getters, `setup_path()`, `execv_cmd()`, `execl_cmd()`, `system_path()`, and `extract_argv0_path()`.

## Control Flow
Header only; callers initialize configuration, optionally extract argv0 path and set exec path, call `setup_path()`, then dispatch commands through `execv_cmd()`/`execl_cmd()`.

## Dependencies
Depends on implementation in `exec-cmd.c` and `subcmd_config` definitions reachable there.

## Integration Points
Included by command frontends, help discovery code, and run-command wrappers needing the configured exec path.

## Risks
Comments note `get_argv_exec_path()` and `system_path()` return malloc-owned strings; callers must free them. Varargs `execl_cmd()` requires a NULL terminator.

## Test/Build Signals
Build consumers with this header and verify ownership with leak checks around returned path strings.
