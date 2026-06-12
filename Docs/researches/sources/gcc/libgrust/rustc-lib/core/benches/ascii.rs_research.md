# Research: sources/gcc/libgrust/rustc-lib/core/benches/ascii.rs

## Purpose
Benchmark suite exploring alternative implementations of ASCII uppercasing and ASCII classification across short, medium, and long inputs.

## Important APIs/Data Structures
Defines helper `branchless_to_ascii_upper_case`, large macro-generated benchmark families, static inputs `SHORT`, `MEDIUM`, `LONG`, and lookup-table based cases alongside libcore calls.

## Control Flow
Macro expansion creates modules for multiple input sizes; each benchmark copies the input into a vector, runs one transformation or classification strategy, and records byte throughput via `bencher.bytes`.

## Dependencies
Depends on the unstable `test` crate, core slice and ASCII methods, and the sibling `is_ascii` module.

## Integration Points
Integrates as the broad ASCII performance lab for `core`, comparing library implementations against branchless, lookup-table, and fake-SIMD variants.

## Risks
Some benchmark cases are explicitly marked incorrect for certain byte values, so they are performance experiments rather than candidate implementations; macro expansion also makes debugging failures noisier.

## Test/Build Signals
Build signals are the many `#[bench]` functions and byte-count instrumentation; there are no correctness assertions except those implicit in using stable APIs.
