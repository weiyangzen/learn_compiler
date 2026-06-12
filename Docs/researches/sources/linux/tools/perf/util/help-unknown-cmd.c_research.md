# Research: sources/linux/tools/perf/util/help-unknown-cmd.c

## Purpose

`help-unknown-cmd.c` handles user input when `perf` is invoked with an unknown subcommand. It loads known command names, computes edit-distance suggestions, prints "did you mean" diagnostics, and optionally autocorrects to a single best command based on `help.autocorrect`.

## Important APIs/Data Structures

The exported API is `help_unknown_cmd(const char *cmd, struct cmdnames *main_cmds)`, which returns an assumed replacement command only when autocorrection is enabled and there is exactly one best candidate. It otherwise returns `NULL` after printing diagnostics.

Important supporting pieces are the static `autocorrect` configuration variable, `perf_unknown_cmd_config()` for reading `help.autocorrect`, `levenshtein_compare()` for sorting candidates by stored distance and name, and `add_cmd_list()` for merging external command names into the main command list.

## Control Flow

`help_unknown_cmd()` reads perf config, calls `load_command_list("perf-", ...)`, merges auxiliary commands into `main_cmds`, sorts and deduplicates names, then reuses each `cmdname->len` field to store Levenshtein distance from the unknown command. It sorts by distance, counts ties for the best distance, and either autocorrects a unique best match or prints an error plus suggestions when the best distance is below six.

If `autocorrect` is positive, it waits `autocorrect * 100` milliseconds through `poll(NULL, 0, ...)` before returning the assumed command.

## Dependencies

The file depends on perf config parsing, command-list helpers from subcmd, `levenshtein.h`, allocation helpers including `alloc_nr()` and `zfree()`, and standard I/O/polling. It also includes `builtin.h` to integrate with perf command dispatch definitions.

## Integration Points

The main perf command dispatcher calls this helper after failing to resolve a subcommand. Returned non-NULL command names are used as if the user typed the corrected command; NULL keeps normal error handling. The function mutates and partially owns entries inside `main_cmds`, so it is coupled to subcmd command-list lifetime rules.

## Risks

The code deliberately overwrites `cmdname->len` with edit distance, so callers must not expect original name lengths after this function. The autocorrect path sets the selected `main_cmds->names[0]` slot to NULL before cleanup to keep the returned string alive; changes to `clean_cmdnames()` ownership could invalidate that assumption. Suggestions are threshold-based and can omit useful candidates when distance is six or more.

## Test/Build Signals

Build checks should verify subcmd and Levenshtein symbols resolve. Runtime signals include unknown command diagnostics, single and multiple suggestion output, `help.autocorrect` disabled, immediate autocorrect with negative config values, delayed autocorrect with positive values, and graceful behavior when command-list allocation fails.
