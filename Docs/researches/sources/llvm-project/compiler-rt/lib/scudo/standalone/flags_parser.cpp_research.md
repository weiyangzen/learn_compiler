# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/flags_parser.cpp

## Purpose
`flags_parser.cpp` implements Scudo’s simple runtime option parser for `name=value` flag strings.

## Important APIs/data structures
`UnknownFlagsRegistry` stores up to 16 unrecognized names and prints warnings later. `FlagParser` implements `printFlagDescriptions`, `parseString`, `parseStringPair`, `registerFlag`, and the internal tokenizer/handler. Supported `FlagType` values are bool and int.

## Control flow
`parseString` saves current parser state, scans separator-delimited flags, parses quoted or unquoted values, and dispatches to `runHandler`. `runHandler` matches a registered name, parses bool values such as `0/no/false` or `1/yes/true`, parses ints with `strtol`, stores into the registered variable, or records unknown names as nonfatal warnings.

## Dependencies
It depends on `flags_parser.h`, `common.h`, `report.h`, libc parsing routines, and `Printf`/`reportError` reporting paths.

## Integration points
`flags.cpp` uses this parser during allocator initialization for compile-time, weak-hook, and environment options. `reportUnrecognizedFlags()` is called after initialization.

## Risks
The parser stores raw pointers to flag variables, so registration type correctness is critical. `UnknownFlagsRegistry::add` hard-checks if more than 16 unknown flags are seen. Prefix matching relies on checking the separator character after the registered name.

## Test/build signals
Flag parser unit tests should cover separators, quotes, malformed values, unknown flags, integer overflow, bool aliases, and nested `parseString` state restoration.
