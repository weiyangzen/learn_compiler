# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_flag_parser.cpp

## Purpose
`sanitizer_flag_parser.cpp` implements the runtime option parser used by sanitizer tools. It parses environment strings and include files into registered flag handlers while preserving low-level allocation and libc independence.

## Important APIs/Data Structures
`FlagParser` owns a low-level allocated array of registered `Flag` entries. `UnknownFlags` tracks up to 20 unrecognized names and reports them later. Important functions include `ParseString`, `ParseStringFromEnv`, `ParseFile`, `PrintFlagDescriptions`, `RegisterHandler`, and `ReportUnrecognizedFlags`.

## Control Flow
Parsing skips separators, reads `name=value`, supports quoted values, duplicates name/value strings into the global low-level allocator, and dispatches to a matching handler. Unknown names are recorded but do not immediately fail. Malformed syntax or handler parse failure calls `Die()`. After parsing, `malloc_context_size` is clamped to at least one.

## Dependencies
The file includes `sanitizer_flag_parser.h`, `sanitizer_common.h`, `sanitizer_flags.h`, and `sanitizer_libc.h`. It depends on `GetEnv`, `ReadFileToBuffer`, `UnmapOrDie`, `GetGlobalLowLevelAllocator`, `Printf`, and global common flags.

## Integration Points
Tool runtimes register common and tool-specific options, parse environment variables, then call common initialization. `include` and `include_if_exists` are implemented in `sanitizer_flags.cpp` but call back into `FlagParser::ParseFile`.

## Risks
The parser has fixed limits: 200 registered flags and 20 queued unknown flags. Values are allocated permanently from a low-level allocator. Syntax is intentionally simple; missing `=`, unterminated quotes, and invalid typed values abort initialization.

## Test/Build Signals
Tests should cover boolean, integer, pointer-sized, string, and signal-mode handlers; separators including comma/colon/space; quoted values; include files; unknown flag reporting; and fatal syntax errors during sanitizer startup.
