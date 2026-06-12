# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/tests/macro_trailing_commas.rs

## Purpose
This integration test checks a specific macro-API compatibility detail: the `is_*_feature_detected!` macros must accept both a plain string literal and the same literal followed by a trailing comma.

## Important APIs/Data Structures
- Architecture-specific `is_*_feature_detected!` macros.
- Target-gated tests for ARM, AArch64, PowerPC, PowerPC64, and x86/x86_64.

## Control Flow
Each target-specific test invokes a representative macro twice, once without and once with a trailing comma. The result is ignored; successful parsing and type-checking are the real assertions.

## Dependencies
- `std_detect` macros.
- Nightly `stdsimd` feature.

## Integration Points
This file protects downstream macro-call syntax, especially in generated or formatted code where trailing commas are common.

## Risks
- Narrow scope; it only validates one invocation shape per architecture.

## Test/Build Signals
The presence of this test shows macro usability is treated as part of the stable behavior of the unstable API surface, even though feature values themselves vary by host.
