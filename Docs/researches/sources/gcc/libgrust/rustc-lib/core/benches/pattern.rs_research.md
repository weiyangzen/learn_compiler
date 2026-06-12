# Research: sources/gcc/libgrust/rustc-lib/core/benches/pattern.rs

## Purpose
Microbenchmarks comparing `starts_with` and `ends_with` using `char` patterns versus `&str` patterns on the same input text.

## Important APIs/Data Structures
Uses `black_box`, `Bencher`, and repeated calls to `starts_with` and `ends_with`.

## Control Flow
Each benchmark loops 1024 times per iteration over one fixed string and black-boxes the boolean result to measure pattern-dispatch cost.

## Dependencies
Depends on the unstable test harness and the pattern APIs on `str`.

## Integration Points
Integrates into the bench suite as coverage for string-pattern matching overhead.

## Risks
The workload is intentionally tiny and cache-hot, so it emphasizes call and dispatch cost rather than realistic application behavior.

## Test/Build Signals
Build signals are the four `#[bench]` functions.
