# Research: sources/gcc/libgrust/rustc-lib/core/benches/num/flt2dec/strategy/grisu.rs

## Purpose
Benchmarks for the Grisu float-to-decimal strategy parallel to the Dragon benchmarks, covering shortest and exact formatting on small and maximal finite inputs.

## Important APIs/Data Structures
Uses `core::num::flt2dec::strategy::grisu::*`, redefines a local `decode_finite`, and relies on `MaybeUninit` buffers and `MAX_SIG_DIGITS`.

## Control Flow
Like the Dragon file, it pre-decodes selected floats and repeatedly calls `format_shortest` or `format_exact` with several buffer-size regimes.

## Dependencies
Depends on the unstable Grisu strategy internals and the unstable test harness.

## Integration Points
Integrates as the comparison point against Dragon within the numeric formatting benchmark suite.

## Risks
Duplicated helper logic relative to the parent and Dragon file can drift; as with Dragon, these are algorithm microbenchmarks rather than full API benchmarks.

## Test/Build Signals
Build signals are the family of `#[bench]` functions and use of unstable internal strategy APIs.
