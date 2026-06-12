# Research: sources/linux/tools/lib/subcmd/help.c

## Purpose
Discovers, stores, filters, sorts, and prints available subcommands.

## Important APIs/Data Structures
Operates on `struct cmdnames`/`struct cmdname`. Public helpers include `add_cmdname()`, `clean_cmdnames()`, `cmdname_compare()`, `uniq()`, `exclude_cmds()`, `load_command_list()`, `list_commands()`, and `is_in_cmdlist()`.

## Control Flow
`load_command_list()` scans the configured exec path into main commands, scans each `PATH` entry into secondary commands, sorts both lists, removes duplicates, and excludes main commands from secondary commands. `list_commands()` computes the longest command name and prints columns sized from terminal dimensions.

## Dependencies
Uses directory/stat/ioctl/terminal libc APIs, `linux/string.h`, `subcmd-util.h`, `help.h`, and `exec-cmd.h`.

## Integration Points
Used by command frontends to implement help and command listing. It depends on `get_argv_exec_path()` from `exec-cmd.c`.

## Risks
`list_commands_in_dir()` appends directory entries to a persistent buffer without resetting to the directory prefix, which can produce incorrect paths if `astrcat()` does not truncate externally. Executability only checks user execute bit. Terminal sizing uses stdout fd 1 and environment fallbacks.

## Test/Build Signals
Test command discovery across exec path and `PATH`, `.exe` suffix stripping, duplicate removal, exclusion, column formatting with `COLUMNS`, and cleanup under leak checkers.
