# Research: sources/gcc/libgrust/rustc-lib/core/benches/fmt.rs

## Purpose
Formatting and writer microbenchmarks comparing direct writes, trait-object writes, macros, and large integer formatting.

## Important APIs/Data Structures
Uses `std::fmt::Write`, `std::io::Write`, `test::Bencher`, and standard formatting macros.

## Control Flow
Each benchmark builds either a `Vec<u8>` or `String`, then repeatedly writes plain text, formatted text, or debug text, with additional cases formatting integer extremes via `format!`.

## Dependencies
Depends on the unstable test harness plus standard formatting and I/O traits.

## Integration Points
Integrates into the `corebenches` harness as the main formatting throughput and dispatch-cost benchmark set.

## Risks
Because many cases allocate a fresh buffer every iteration, results blend formatting costs with allocation and dynamic-dispatch overhead; they are comparison tools rather than isolated microkernels.

## Test/Build Signals
Build signals are the many `#[bench]` targets and use of `black_box` for integer formatting cases.
