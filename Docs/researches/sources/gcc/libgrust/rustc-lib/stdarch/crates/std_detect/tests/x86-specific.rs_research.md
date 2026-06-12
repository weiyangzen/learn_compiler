# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/tests/x86-specific.rs

## Purpose
This integration test provides targeted x86/x86_64 validation by comparing `std_detect` results to the external `cupid` CPUID parser and by checking environment-override behavior when that cargo feature is enabled.

## Important APIs/Data Structures
- `cupid::master()` feature information object.
- `is_x86_feature_detected!` macro for many x86 feature strings.
- Optional `RUST_STD_DETECT_UNSTABLE` environment override logic.

## Control Flow
`dump()` prints the feature surface for inspection. `compare_with_cupid()` asserts one-by-one equivalence between `std_detect` macro results and `cupid`’s CPUID-derived answers across a large feature set. When `std_detect_env_override` is enabled, `env_override_no_avx()` reads a space-delimited disable list from `RUST_STD_DETECT_UNSTABLE` and checks that disabled features disagree with the raw hardware view where appropriate.

## Dependencies
- `cupid`.
- `std_detect` macros.
- Optional `std::env`.

## Integration Points
This file is the strongest external oracle for `detect/os/x86.rs`. It validates both raw feature mapping and higher-level override behavior exposed by the crate.

## Risks
- The comparison assumes `cupid` and `std_detect` model the same feature semantics.
- The environment override test only checks AVX/AVX2 cases and only when the features are present.

## Test/Build Signals
The breadth of asserted features makes this a high-value regression signal for x86 runtime detection.
