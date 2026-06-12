# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_flags.cpp

## Purpose
`sanitizer_flags.cpp` owns the shared `CommonFlags` instance and registration/initialization logic for options common to sanitizer runtimes. It also implements `%` substitutions for flag values and include-file option handling.

## Important APIs/Data Structures
The global `CommonFlags common_flags_dont_use` stores active common options. `CommonFlags::SetDefaults` and `RegisterCommonFlags` are generated from `sanitizer_flags.inc`. `SubstituteForFlagValue` supports `%b` for process basename, `%p` for PID, and `%d` for binary directory. `FlagHandlerInclude` parses `include` and `include_if_exists`.

## Control Flow
Initialization sets defaults from the flag table, parsers register handlers, environment/file parsing mutates the flags, and `InitializeCommonFlags` finalizes derived state. Include flags optionally substitute `%` escapes, parse the target file, and free temporary mmap storage. `coverage` is forced on when `html_cov_report` is enabled, then verbosity and platform flags are initialized.

## Dependencies
The file includes `sanitizer_flags.h`, `sanitizer_common.h`, `sanitizer_flag_parser.h`, `sanitizer_libc.h`, `sanitizer_linux.h`, and `sanitizer_list.h`. It depends on `GetProcessName`, `ReadBinaryDir`, PID helpers, mmap helpers, and `InitializePlatformCommonFlags`.

## Integration Points
Every sanitizer runtime uses this file to share common option behavior. `sanitizer_file.cpp` reads logging-related fields from `common_flags()`. The parser include options integrate with `FlagParser::ParseFile`.

## Risks
Flag defaults are macro-generated, so mistakes in `sanitizer_flags.inc` affect structure layout, registration, and descriptions together. `%` substitution has fixed buffer limits and asserts on overflow. Include parsing can recurse through parser calls.

## Test/Build Signals
Tests should verify default values, registration of all common flags, include and include-if-exists behavior, `%b/%p/%d` expansion, `html_cov_report` forcing coverage, and platform-specific finalization.
