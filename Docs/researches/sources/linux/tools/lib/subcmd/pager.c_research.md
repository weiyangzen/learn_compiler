# Research: sources/linux/tools/lib/subcmd/pager.c

## Purpose
Pipes command output through a pager when appropriate.

## Important APIs/Data Structures
Public functions are `pager_init()`, `force_pager()`, `setup_pager()`, `pager_in_use()`, and `pager_get_columns()`. Static state includes `forced_pager`, `spawned_pager`, `pager_columns`, `pager_argv`, and `pager_process`.

## Control Flow
`setup_pager()` checks terminal state and pager configuration, chooses forced/env/default pager, starts `sh -c <pager>` through `start_command()`, redirects stdout and possibly stderr to the child pipe, registers signal handlers and `atexit()` cleanup, and later waits for the pager. `pager_preexec()` waits for input and sets `LESS=FRSX`.

## Dependencies
Uses `run-command.h`, `sigchain.h`, `subcmd-config.h`, libc fd/signal/ioctl/select APIs.

## Integration Points
Called by usage/help printing in parse-options and by frontends that want paged output.

## Risks
Process-global redirection of stdout/stderr affects all later output. Pager command is executed through the shell. Cleanup closes fd 1 and waits, so repeated or embedded use requires care.

## Test/Build Signals
Test no-TTY behavior, forced pager, `PAGER=cat`, fallback pager selection, column calculation, signal cleanup, and failed `start_command()` handling.
