# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/flags_test.cpp

## Purpose
This unit test validates Scudo flag parsing, default flag registration, environment initialization, unrecognized-flag cleanup, and optional GWP-ASan flag parsing.

## Important APIs/Data Structures
The file uses `scudo::FlagParser`, `scudo::FlagType`, `scudo::Flags`, `registerFlags`, `initFlags`, `getFlags`, and `reportUnrecognizedFlags`. Helpers `testFlag` and `testTwoFlags` register bool/int flags and parse strings containing spaces, colons, tabs, newlines, quotes, and common suffix names.

## Control Flow
Basic tests parse valid bool and int values, then death tests assert malformed inputs abort with expected diagnostics. Multi-flag tests check ordering and separators. Allocator flag tests register the real `Flags` structure, override selected defaults, parse a Scudo option string, and verify fields changed. `InitFlagsEnv` temporarily sets `SCUDO_ALLOCATION_RING_BUFFER_SIZE`, calls `initFlags`, and restores the old environment.

## Dependencies
The file includes `flags.h`, `flags_parser.h`, `tests/scudo_unit_test.h`, and `<string.h>`. The GWP-ASan section is compiled only when `GWP_ASAN_HOOKS` is defined.

## Integration Points
Allocator initialization depends on the same parser for `SCUDO_OPTIONS`, wrapper default options, and environment-derived knobs. This test protects the contract that parser errors become Scudo death reports and recognized allocator flags map to the expected `Flags` fields.

## Risks
The tests mutate process environment and global flag state, so ordering with other tests can matter if reset behavior regresses. Death-test regexes couple the tests to diagnostic wording. GWP-ASan coverage is conditional and absent from builds without the hook macro.

## Test/Build Signals
Passing tests confirm bool/int parsing, flag separators, suffix disambiguation, real allocator flag registration, and `SCUDO_ALLOCATION_RING_BUFFER_SIZE` environment handling. Death-test support must be enabled to validate invalid-input aborts.
