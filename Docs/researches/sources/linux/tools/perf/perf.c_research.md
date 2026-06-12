# Research: sources/linux/tools/perf/perf.c

## Purpose
`perf.c` is the top-level dispatcher for the perf command-line tool. It initializes perf-wide services, parses global options, maps command names to built-in implementations, tries dashed external commands when needed, and falls back to help for unknown commands.

## Important APIs/Data Structures
The central table is `commands[]`, an array of `struct cmd_struct` records binding command names such as `stat`, `record`, `report`, `top`, `trace`, and `kvm` to `cmd_*` functions declared through the included perf headers. `struct pager_config` carries per-command pager/browser configuration while `options[]` describes global option spellings for listing and validation. Important helper entry points include `handle_options`, `run_builtin`, `handle_internal_command`, `execv_dashed_external`, `run_argv`, `libperf_print`, and `main`.

## Control Flow
`main` sets up debug handling, exec path handling, the pager, libperf printing, configuration, and the build-id directory. It special-cases `perf-<cmd>` invocation names and `trace`, then strips global options before choosing a command. Command execution loops through `run_argv`: first `handle_internal_command` checks the built-in table, then `execv_dashed_external` tries a `perf-<cmd>` executable. If a command is unknown, `help_unknown_cmd` is offered once before final failure. Built-in commands run through `run_builtin`, which applies browser/pager config, calls the command function, shuts down config/browser state, and checks stdout errors.

## Dependencies
This file depends on the perf built-in command declarations, libsubcmd exec and option helpers, perf config/cache/build-id utilities, tracing path helpers, libperf initialization, UI/browser shutdown, pthread signal helpers, and standard C/POSIX APIs such as `fopen`, `fstat`, `fflush`, `fclose`, `setenv`, and `asprintf`.

## Integration Points
It is the executable front door for all perf subcommands. Global options like `--exec-path`, `--html-path`, `--debugfs-dir`, `--buildid-dir`, `--debug`, and `--debug-file` affect later command behavior before subcommand dispatch. The `commands[]` table is the integration point for adding or removing built-in commands, while `execv_dashed_external` preserves compatibility with separately installed `perf-*` commands.

## Risks
Command table mistakes can hide commands, route users to the wrong implementation, or make help suggestions misleading. Global option parsing mutates `argv` and `argc`, so off-by-one errors affect every command. Pager/browser decisions happen before command execution and may change output behavior. `--debug-file` opens a global file handle, so error paths must close it. Conditional compilation around trace/event/ELF features means command availability depends on build-time libraries.

## Test/Build Signals
Useful checks are a successful perf build, `perf --list-cmds`, `perf --list-opts`, `perf help`, `perf --version`, and representative built-ins such as `perf stat` or `perf list`. Negative-path signals include unknown-command help suggestions, missing argument diagnostics for options requiring a value, and successful execution of a dashed external command when present.
