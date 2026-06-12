# Research: sources/linux/tools/net/ynl/ynltool/main.c

## Purpose

`main.c` is the top-level entry point and command dispatcher for `ynltool`.

## Important APIs and Data Structures

Global state includes `bin_name`, `json_wtr`, `pretty_output`, and `json_output`. The `commands` table maps `help`, `page-pool`, `qstats`, and `version`. Important helpers are `cmd_select()`, `is_prefix()`, `detect_common_prefix()`, `p_err()`, `p_info()`, `usage()`, and `clean_and_exit()`.

## Control Flow

`main()` parses global options `--version`, `--help`, `--json`, and `--pretty`, creates the JSON writer when needed, strips parsed options, then either prints version or dispatches to a subcommand. `cmd_select()` allows prefix matching and records the active help callback for `usage()`. Errors print either JSON error objects or human-readable stderr.

## Dependencies

It depends on standard C libraries, getopt, varargs, and `main.h`, which brings in JSON writer declarations and subcommand prototypes.

## Integration Points

Subcommands implemented in `page-pool.c` and `qstats.c` are reached through this dispatcher. The Makefile injects `SRC_VERSION` used by the version command.

## Risks

Prefix matching can be ambiguous; subcommands must use `detect_common_prefix()` where needed. JSON mode requires all paths to destroy the writer after balanced output. `usage()` exits with `-1`.

## Test and Build Signals

Good signals are successful `ynltool help`, `ynltool version`, JSON version output, correct dispatch to page-pool/qstats, and clear errors for unknown options or commands.
