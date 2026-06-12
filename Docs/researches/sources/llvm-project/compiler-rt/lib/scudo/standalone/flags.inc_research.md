# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/flags.inc

## Purpose
`flags.inc` is the macro include file listing Scudo’s built-in runtime flags, their types, defaults, and descriptions.

## Important APIs/data structures
The file requires `SCUDO_FLAG` to be defined by the including context. It declares flags for quarantine sizing, mismatch checks, Fuchsia zero-on-dealloc threshold, allocation fill behavior, `may_return_null`, release interval, and allocation ring-buffer size.

## Control flow
There is no executable flow. `flags.h` expands this file into `Flags` fields, `flags.cpp` expands it into defaults and parser registrations, and help output uses the descriptions registered from this data.

## Dependencies
It depends on including files to define `SCUDO_FLAG` and on `SCUDO_FUCHSIA` to conditionally expose `zero_on_dealloc_max_size`.

## Integration points
Values here feed `Allocator::init`, which sets quarantine parameters, fill options, mismatch options, release cadence, and tracking buffer behavior.

## Risks
Changing defaults changes allocator security/performance tradeoffs globally. Adding flags can exceed `FlagParser::MaxFlags`, especially when GWP-ASan options are also registered. Fuchsia-only flags must not be referenced on other platforms.

## Test/build signals
Builds that expand `flags.inc` in both declaration and registration contexts are the main signal. Runtime tests with `SCUDO_OPTIONS` should verify each flag name and default.
