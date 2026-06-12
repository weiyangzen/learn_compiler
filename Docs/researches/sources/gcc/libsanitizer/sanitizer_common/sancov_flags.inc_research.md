# Research: sources/gcc/libsanitizer/sanitizer_common/sancov_flags.inc

## Purpose
This file is the macro table that defines sanitizer coverage runtime flags. It is included multiple times under different `SANCOV_FLAG` macro definitions to generate struct fields, default assignments, and parser registrations.

## Important APIs/data structures
- `symbolize`: whether dumped coverage should be symbolized by the `sancov` tool after dumping.
- `help`: whether to print flag descriptions.

## Control flow
There is no runtime logic here. The file is declarative and relies entirely on the includer’s `SANCOV_FLAG` macro.

## Dependencies
The includer must define `SANCOV_FLAG(Type, Name, DefaultValue, Description)`. `sancov_flags.h` and `sancov_flags.cpp` are the primary consumers.

## Integration points
Changing this file changes the layout of `SancovFlags`, its defaults, and the set of accepted runtime options. It is the canonical source of truth for `sancov` configuration.

## Risks
The table is tiny, which is good for maintenance, but it means every row is effectively part of the public runtime contract. The file also contains a spelling mistake in the `#error` message (`Defnine`), which is harmless functionally but a minor maintenance signal.

## Test/build signals
This is compile-time data only. The descriptions reveal the expected runtime behaviors worth testing: environment parsing, help output, and whether coverage dump workflows respect the `symbolize` toggle.
