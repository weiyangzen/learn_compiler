# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_flags.inc

## Purpose
Provides the central macro list of RTSan runtime flags and their defaults/descriptions.

## Important APIs/Data Structures
Requires `RTSAN_FLAG` to be defined by the includer. Defines `halt_on_error`, `print_stats_on_exit`, `suppressions`, and `suppress_equal_stacks` with types, defaults, and help text.

## Control Flow
There is no runtime flow. Inclusion fails at preprocessing time if `RTSAN_FLAG` is not defined.

## Dependencies
Depends on includers such as `rtsan_flags.h` and `rtsan_flags.cpp` to provide a compatible `RTSAN_FLAG(Type, Name, DefaultValue, Description)` macro.

## Integration Points
Generates fields in `Flags`, default values, and parser registrations. `rtsan.cpp`, `rtsan_stats.cpp`, and `rtsan_suppressions.cpp` consume the resulting flag fields.

## Risks
Defaults are behaviorally significant: `halt_on_error=true` drives process termination and tests, while `suppress_equal_stacks=true` changes report counting. Any new flag needs parser and docs behavior verified through all macro expansion sites.

## Test/Build Signals
RTSan tests rely on halt-on-error and exit-code behavior. Flag parser tests or runtime runs with `RTSAN_OPTIONS=help=1` can validate descriptions and parsing.

