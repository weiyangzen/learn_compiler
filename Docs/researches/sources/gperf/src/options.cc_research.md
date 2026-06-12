# Research: sources/gperf/src/options.cc

## Purpose
`options.cc` implements gperf's command-line parser and option state management. It owns the global `Options option` instance, prints usage/version text, validates and normalizes user input, and provides reproducible command-line echoing for generated output comments.

## Important APIs/data structures
- Global objects:
  - `Options option`: shared configuration for the whole program.
  - `const char *program_name`: used in diagnostics and usage text.
- Static defaults such as `DEFAULT_FUNCTION_NAME`, `DEFAULT_HASH_NAME`, `DEFAULT_WORDLIST_NAME`, `DEFAULT_DELIMITERS`, and `DEFAULT_JUMP_VALUE`.
- `Options::short_usage(FILE*)` and `Options::long_usage(FILE*)`: emit brief/full CLI help.
- `Options::Options()`: initializes all default language, naming, and tuning fields.
- `Options::~Options()`: when `DEBUG` is enabled, dumps the final option state and key positions to `stderr`.
- `PositionStringParser`: local helper class that tokenizes `-k/--key-positions` strings, including ranges and `$`.
- `Options::set_language(...)`: translates a string into mutually exclusive language flags.
- `Options::parse_options(...)`: main `getopt_long` loop.
- `long_options[]`: maps GNU long options to short-option switch cases and custom `CHAR_MAX + n` values.

## Control flow
`parse_options` records `argv`, then iterates with `getopt_long`. Each switch case mutates `_option_word` or a related field:
- Simple flags set bits such as `COMP`, `CONST`, `DEBUG`, `DUP`, `INCLUDE`, `SHAREDLIB`, `TYPE`, `NOTYPE`, `SEVENBIT`, `UPPERLOWER`, and `NULLSTRINGS`.
- Naming options directly replace generated identifiers like `_hash_name`, `_function_name`, `_class_name`, and `_wordlist_name`.
- Numeric options normalize values:
  - `-j` rejects negatives and coerces even jumps to odd.
  - `-m` clamps negative iteration counts to `0`.
  - `-s` parses float or ratio syntax, supports historical negative shorthand, and warns on extreme values.
  - `-S` requires a positive switch count.
- `-k` routes through `PositionStringParser`, converts 1-based user positions to 0-based internal positions, supports `*` and `$`, sorts positions in reverse order, and rejects duplicates/empty selections.
- `-h` and `-v` terminate immediately after printing help/version text.
- After option parsing, it accepts at most one trailing input filename and rejects extras.

`print_options` later re-emits the original command line as a sanitized comment. It strips directory prefixes and `.exe` suffixes from argv[0] for reproducible builds and applies shell-safe quoting heuristics.

## Dependencies
- `<stdlib.h>`, `<string.h>`, `<ctype.h>`, `<limits.h>` for parsing and validation.
- `filename.h` for slash detection when canonicalizing `argv[0]`.
- `getopt.h` for GNU-style option parsing.
- `version.h` for `version_string`.
- `positions.h` via `options.h` for key-position storage and iteration.

## Integration points
- `search.cc` consumes parsed algorithm options and numeric tuning fields directly from the global `option`.
- `output.cc` consumes language selection, generated names, include/const/switch/global flags, delimiter settings, and `print_options()` output.
- Front-end code not shown here must call `option.parse_options(argc, argv)` early, before any search or code generation.

## Risks
- Invalid CLI values often terminate the process with `exit(1)`, so callers cannot recover programmatically.
- `-i` warning text says the initial value should be non-zero, but the actual check is `< 0`; the diagnostic and validation rule are not aligned.
- The parser writes raw `optarg` pointers into object fields, so any non-standard caller that mutates or frees argv storage would break assumptions.
- Global mutable state plus process termination on parse errors makes reuse as an embeddable library difficult.
- `PositionStringParser` allows a wide syntax surface; regressions there would directly affect hash semantics.

## Test/build signals
- Presence of `options.icc` inclusion under non-optimized builds shows there are inline accessor definitions that need to compile in both modes.
- CLI tests should cover:
  - `-k` parsing for single positions, ranges, `$`, `*`, duplicates, and invalid syntax.
  - Language switching with `-L`.
  - numeric normalization for `-j`, `-m`, `-s`, and `-S`.
  - `--help` and `--version` early exits.
  - reproducible `print_options()` formatting.
- Build signal is strong because this file ties together `getopt`, `version`, `Positions`, and the global `option` object used across the generator.
