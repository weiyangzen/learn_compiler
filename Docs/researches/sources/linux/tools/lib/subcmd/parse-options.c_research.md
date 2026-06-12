# Research: sources/linux/tools/lib/subcmd/parse-options.c

## Purpose
Implements Git/perf-style command-line option parsing, usage rendering, hidden/help-all handling, subcommand listing, and option mutation helpers.

## Important APIs/Data Structures
Public APIs are `parse_options()`, `parse_options_subcommand()`, `usage_with_options()`, `usage_with_options_msg()`, `parse_options_usage()`, `parse_opt_verbosity_cb()`, `set_option_flag()`, and `set_option_nobuild()`. Uses `struct option` and `struct parse_opt_ctx_t` from the header plus global `error_buf`.

## Control Flow
Parsing starts with `parse_options_start()`, then `parse_options_step()` walks argv, handling short clusters, long options, negation, abbreviations, internal help, `--`, unknowns, and exclusivity. `get_value()` applies type-specific conversion or callback dispatch. `parse_options_end()` compacts remaining args. Usage printing orders options and optionally filters by argv search terms.

## Dependencies
Includes Linux type/string/compiler headers, `subcmd-util.h`, `parse-options.h`, `subcmd-config.h`, and `pager.h`.

## Integration Points
Command frontends declare option arrays with macros from `parse-options.h` and call this parser before executing subcommands.

## Risks
Several paths call `exit()`, so the parser is not library-pure. Ambiguous abbreviation and negation behavior is complex. Numeric conversion uses `strtol`/`strtoul` without explicit range checks. `error_buf` is global state.

## Test/Build Signals
Cover every option type, optional/default args, no-empty strings, negation, disabled/nobuild options, exclusive groups, short clusters, abbreviations, unknown preservation, internal help/list options, and subcommand usage generation.
