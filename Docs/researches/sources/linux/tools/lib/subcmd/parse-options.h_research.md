# Research: sources/linux/tools/lib/subcmd/parse-options.h

## Purpose
Defines the public option descriptor model, option-construction macros, parser flags, return codes, and parser APIs.

## Important APIs/Data Structures
`enum parse_opt_type`, `enum parse_opt_flags`, `enum parse_opt_option_flags`, `struct option`, `parse_opt_cb`, and `struct parse_opt_ctx_t` are the core data structures. Macros such as `OPT_BOOLEAN`, `OPT_STRING`, `OPT_INTEGER`, `OPT_CALLBACK`, and `OPT__VERBOSITY` construct option arrays with type checking via `check_vtype`.

## Control Flow
Header only; callers declare a NULL/`OPT_END()`-terminated option array and pass it to `parse_options()` or `parse_options_subcommand()`. Incremental parser return constants support internal parser steps.

## Dependencies
Includes `linux/kernel.h`, `stdbool.h`, and `stdint.h`; assumes Linux types like `u64` are available.

## Integration Points
Used throughout Linux tools for consistent CLI behavior and generated usage text.

## Risks
Macro initializers depend on exact `struct option` field order in a few shorthand macros. `check_vtype` uses GNU C `typeof`, so the header expects a GNU-compatible compiler. Comments note parser APIs may call `exit()`.

## Test/Build Signals
Compile option arrays under `-Werror`, validate type-checking catches wrong pointer types, and run parse-options behavioral tests from implementation report.
