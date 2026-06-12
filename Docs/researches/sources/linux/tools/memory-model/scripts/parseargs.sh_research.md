# Research: sources/linux/tools/memory-model/scripts/parseargs.sh

## Purpose
`parseargs.sh` provides shared option parsing and default LKMM environment initialization for the memory-model shell scripts. It normalizes command-line flags into exported `LKMM_*` variables.

## Important APIs/Data Structures
The exported variables are `LKMM_DESTDIR`, `LKMM_HERD_OPTIONS`, `LKMM_HW_MAP_FILE`, `LKMM_JOBS`, `LKMM_PROCS`, `LKMM_TIMEOUT`, and `LKMM_TIMEOUT_CMD`. `initparam()` initializes a variable only if it is unset and records a `*_DEF` value for help output. `checkarg()` validates option arguments with required and forbidden regexes.

## Control Flow
The script creates a temporary helper directory, initializes defaults, defines usage helpers, loops over arguments, handles long options and `-jN`, validates values, creates `--destdir` if needed, stops parsing at `--`, computes the timeout wrapper command, and removes its temporary directory.

## Dependencies
It uses POSIX shell, `getconf`, `grep`, `sed`, `mkdir`, and `rm`. It is meant to be sourced, so it also mutates the caller's positional arguments with `shift`.

## Integration Points
All litmus history/check scripts rely on this file for a common user interface and environment contract. `runlitmus.sh` consumes `LKMM_TIMEOUT_CMD`, `LKMM_HERD_OPTIONS`, `LKMM_HW_MAP_FILE`, `LKMM_DESTDIR`, and `LKMM_JOBS`.

## Risks
Because the script is sourced, its temporary variable names and shifts affect caller state. Some argument values are later used in shell-generated commands by other scripts, so validation here is an important but incomplete safety boundary.

## Test/Build Signals
Smoke tests should source it with combinations such as `--destdir out --jobs 2 --procs 4 --timeout 10s --` and verify exported values and remaining arguments. Invalid options should print usage and exit from the calling shell context.
