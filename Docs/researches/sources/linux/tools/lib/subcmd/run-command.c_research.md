# Research: sources/linux/tools/lib/subcmd/run-command.c

## Purpose
Starts, monitors, and waits for child processes with optional stdin/stdout/stderr redirection and subcommand execution support.

## Important APIs/Data Structures
Public functions are `start_command()`, `check_if_command_finished()`, `finish_command()`, `run_command()`, and `run_command_v_opt()`. They operate on `struct child_process` from `run-command.h`.

## Control Flow
`start_command()` creates requested pipes, forks, wires file descriptors in the child, applies directory/env/preexec settings, and execs either `execv_cmd()` or `execvp()`. The parent closes unused ends. `wait_or_whine()` converts wait status into negative error/exit codes. Linux `check_if_command_finished()` reads `/proc/<pid>/status` to avoid consuming pipe output.

## Dependencies
Uses POSIX process, pipe, fd, wait, and environment APIs plus `subcmd-util.h`, `run-command.h`, and `exec-cmd.h`.

## Integration Points
Used by pager setup and any `libsubcmd` client that needs to spawn external commands. Integrates with `exec-cmd` when `RUN_EXEC_CMD` is requested.

## Risks
The child calls `die()` after fork for chdir failure, which writes to stderr and exits. File descriptor ownership is subtle: positive `.in`/`.out` are closed by `start_command()`. `/proc` polling is Linux-specific and has fallback behavior elsewhere.

## Test/Build Signals
Tests should cover pipe allocation, inherited vs redirected streams, env mutations, working-directory failure, exec failure code 127, nonblocking finished checks, and `run_command_v_opt()` flags.
