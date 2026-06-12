# Research: sources/linux/tools/lib/subcmd/exec-cmd.c

## Purpose
Manages subcommand execution paths and dispatches external subcommands through a configured executable name.

## Important APIs/Data Structures
Public functions include `exec_cmd_init()`, `system_path()`, `extract_argv0_path()`, `set_argv_exec_path()`, `get_argv_exec_path()`, `setup_path()`, `execv_cmd()`, and `execl_cmd()`. Static state stores `argv_exec_path` and `argv0_path`.

## Control Flow
Initialization fills `subcmd_config` and exports `PREFIX`. Path helpers resolve absolute and relative paths, honoring `PWD` when it matches `getcwd()`. `setup_path()` prepends configured exec path and argv0 path to `PATH`. `execv_cmd()` prepends `subcmd_config.exec_name` before calling `execvp()`.

## Dependencies
Uses libc path/process/environment APIs, `linux/string.h`, `subcmd-util.h`, `exec-cmd.h`, and `subcmd-config.h`.

## Integration Points
Shared by command suites that invoke helper programs named through a common frontend, for example `perf <subcommand>`-style execution.

## Risks
Static path state is process-global. `prepare_exec_cmd()` does not handle allocation failure. `execl_cmd()` enforces `MAX_ARGS` and reports overflow without execution. Environment mutation affects the whole process and child commands.

## Test/Build Signals
Test relative/absolute paths, `PWD` symlink preservation, env override for exec path, `PATH` construction, too many varargs, and `execvp()` failure behavior.
