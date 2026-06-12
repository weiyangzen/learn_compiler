# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/options_parser.cpp

## Purpose
This file implements the optional parser for GWP-ASan runtime options from strings, `GWP_ASAN_OPTIONS`, and weak default-option hooks.

## Important APIs/Data Structures
The internal `OptionParser` stores registered `Option` entries generated from `options.inc`. It supports bool and int option types. Public APIs are `initOptions(const char *)`, `initOptions(Printf_t)`, and `getOptions()`.

## Control Flow
Initialization resets defaults, registers all options, parses the weak `__gwp_asan_default_options()` string, then parses the provided or environment string. Parsing skips separators, reads `name=value` pairs, handles quoted values, sets typed fields, optionally prints help, and disables GWP-ASan if enabled options are invalid.

## Dependencies
It depends on `optional/options_parser.h`, `optional/printf.h`, `utilities.h`, C string/stdlib functions, and `options.inc` for the option table.

## Integration Points
Supporting allocators can link `RTGwpAsanOptionsParser` instead of implementing their own parser. Tests in `tests/options.cpp` validate parsing and default behavior.

## Risks
Unknown options warn but do not fail parsing. Bool parsing uses prefix comparisons, and int parsing relies on `strtol`; malformed quoted or suffix values can lead to warnings and partial parsing. The singleton options object means callers must initialize before reading.

## Test/Build Signals
`tests/options.cpp` is the direct signal. Build also validates that every macro entry in `options.inc` maps to a known `OptionType`.
