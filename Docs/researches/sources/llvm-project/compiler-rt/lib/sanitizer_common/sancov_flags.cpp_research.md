# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sancov_flags.cpp

## Purpose
Implements sanitizer coverage runtime flag storage, defaults, parser registration, and initialization.

## Important APIs/Data Structures
Defines weak `__sancov_default_options`, global `SancovFlags sancov_flags_dont_use_directly`, `SancovFlags::SetDefaults`, `RegisterSancovFlags`, and `InitializeSancovFlags`.

## Control Flow
Initialization gets the global flags object, sets defaults from `sancov_flags.inc`, registers all sancov flags with a `FlagParser`, parses the weak default-options string, parses `SANCOV_OPTIONS` from the environment, reports unrecognized flags, and prints descriptions when `help` is set.

## Dependencies
Depends on `sancov_flags.h`, sanitizer flag parser, sanitizer platform support, and generated macro entries from `sancov_flags.inc`.

## Integration Points
Built into `RTSanitizerCommonCoverage` by sanitizer_common CMake. Sanitizer coverage dumping code reads `__sancov::sancov_flags()` after initialization.

## Risks
Parser order lets environment options override defaults. The weak default-options hook can be supplied by users/tests. Misspelled or incompatible flag entries in the `.inc` file break both defaults and parser registration.

## Test/Build Signals
Sanitizer coverage runtime tests and `SANCOV_OPTIONS=help=1` validate parsing. Builds of `RTSanitizerCommonCoverage` validate linkage.

