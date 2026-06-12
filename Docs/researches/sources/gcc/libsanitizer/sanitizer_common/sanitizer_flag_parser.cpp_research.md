# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_flag_parser.cpp

## Purpose
This file implements the low-level parser for sanitizer runtime flags. It accepts `name=value` pairs from strings, environment variables, and include files, then dispatches parsed values to registered type-specific handlers.

## Important APIs/Data Structures
- `UnknownFlags` accumulates unrecognized option names and reports them later
- `FlagParser::ParseString`, `ParseStringFromEnv`, `ParseFile`
- `FlagParser::RegisterHandler` and `run_handler`
- Internal helpers `parse_flags`, `parse_flag`, `skip_whitespace`, `ll_strndup`

## Control Flow
- `ParseStringFromEnv` fetches the environment value, logs it, and delegates to `ParseString`
- `ParseString` saves parser state so nested include parsing can recurse safely
- `parse_flags` tokenizes separators (`space`, `,`, `:`, newline, tab, CR`) and repeatedly calls `parse_flag`
- `parse_flag` extracts the flag name, parses quoted or unquoted values, then invokes `run_handler`
- Unknown names are recorded non-fatally; malformed syntax or handler parse failures call `Die()`
- After parsing, `malloc_context_size` is clamped to at least `1`

## Dependencies
- `sanitizer_common.h` for allocator and logging helpers
- `sanitizer_flags.h` for post-parse sanity adjustment of common flags
- `sanitizer_libc.h` for string helpers

## Integration Points
`RegisterCommonFlags` from `sanitizer_flags.cpp` uses this parser. Include-file support also depends on `ReadFileToBuffer` and `UnmapOrDie`, tying flag parsing into filesystem support.

## Risks
- Unknown flags are only buffered up to 20 entries.
- Parsing errors are fatal, so malformed environment strings can abort startup.
- Nested parsing is supported, but it relies on correct preservation of `buf_` and `pos_`.

## Test/Build Signals
- Runtime validation is explicit: parser syntax errors print a tool-prefixed message and call `Die()`.
- `ParseFile` caps include size at `1 << 15`, signaling a bounded startup configuration model rather than arbitrary file ingestion.
