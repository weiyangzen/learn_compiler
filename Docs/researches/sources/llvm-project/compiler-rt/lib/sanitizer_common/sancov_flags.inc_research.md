# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sancov_flags.inc

## Purpose
Provides the macro list of sanitizer coverage runtime flags.

## Important APIs/Data Structures
Requires `SANCOV_FLAG` to be defined. Defines `symbolize` defaulting to true and `help` defaulting to false, each with a description.

## Control Flow
There is no runtime flow. Inclusion fails during preprocessing if `SANCOV_FLAG` is missing.

## Dependencies
Depends on including files to define `SANCOV_FLAG(Type, Name, DefaultValue, Description)`.

## Integration Points
`sancov_flags.h` uses this file to generate struct fields, and `sancov_flags.cpp` uses it for defaults and parser registration.

## Risks
The preprocessor error text contains a typo (`Defnine`), but it still catches misuse. Changes to defaults affect sanitizer coverage dump behavior.

## Test/Build Signals
Successful sanitizer_common coverage builds validate macro expansion. Runtime checks with `SANCOV_OPTIONS=symbolize=0` or `help=1` validate parsing.

