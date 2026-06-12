# Research: sources/linux/tools/perf/builtin-help.c

## Purpose

`builtin-help.c` implements `perf help`. It prints common command summaries, lists all commands, or opens command documentation in man, info, or web/html formats.

## Important APIs and Data Structures

- `enum help_format` represents `man`, `info`, `web/html`, or invalid help output.
- `struct man_viewer_list` stores configured viewer names from `man.viewer`.
- `struct man_viewer_info_list` stores configured viewer paths or commands from `man.<viewer>.path` and `man.<viewer>.cmd`.
- `perf_help_config()` parses `help.format`, `man.viewer`, and `man.*` config keys.
- Viewer executors include `exec_man_man()`, `exec_woman_emacs()`, `exec_man_konqueror()`, and `exec_man_cmd()`.
- Public helpers are `list_common_cmds_help()` and `cmd_help()`.

## Control Flow

`cmd_help()` loads the command list, reads perf config, parses `--all`, `--man`, `--web`, and `--info`, then either lists commands, prints the common command table, or dispatches to the selected documentation backend.

For man pages, `show_man_page()` maps the requested command to a page name with `cmd_to_page()`, prepends perf's documentation path to `MANPATH`, tries configured viewers in order, then tries `PERF_MAN_VIEWER`, then falls back to `man`. For info pages, `show_info_page()` sets `INFOPATH` and execs `info perfman <page>`. For web pages, `show_html_page()` verifies the installed HTML documentation directory and delegates to `open_html()`, which normally execs `web--browse`.

## Dependencies

This file depends on perf config/cache helpers, command-list utilities from subcmd help, subcmd run-command and exec-cmd helpers, `strbuf`, system paths such as `PERF_MAN_PATH`, `PERF_INFO_PATH`, and `PERF_HTML_PATH`, and common perf strings such as `perf_usage_string` and `perf_more_info_string`.

## Integration Points

`list_common_cmds_help()` is used to render the default `perf help` command table. `cmd_help()` is a builtin command entry point and accepts the same subcommand list naming used by perf's dispatcher. The man viewer config mirrors Git-style help configuration and lets external tools provide documentation display.

## Risks

Most viewer paths end in `execl*()` and only return on failure, so callers rely on fallback sequencing after failed execs. `cmd_to_page()` allocates when prefixing `perf-` and intentionally leaks in exec-oriented paths. `exec_man_cmd()` shells out through `/bin/sh -c`, so configured commands are trusted config. Documentation availability depends on install-time paths; web and info modes fail if the matching documentation tree is absent.

## Test and Build Signals

Build signals include command-list, config, run-command, and system-path support. Functional signals include default `perf help` printing usage and common commands, `perf help --all` listing loaded commands, `perf help -m diff` attempting the perf-diff man page, `-i` and `-w` selecting info and HTML paths, config-driven `help.format`, configured man viewers, and graceful errors for unsupported formats or missing documentation.
