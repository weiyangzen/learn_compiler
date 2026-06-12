# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/tests/cpu-detection.rs

## Purpose
This integration test exercises the public runtime-detection API across supported architectures by enumerating features and invoking the architecture-specific macros.

## Important APIs/Data Structures
- `std_detect::detect::features()`.
- Architecture macros such as `is_arm_feature_detected!`, `is_aarch64_feature_detected!`, and `is_x86_feature_detected!`.
- Target-gated test functions per architecture/OS combination.

## Control Flow
The always-compiled `all()` test iterates through `features()` and prints every detected feature. Additional target-gated tests print named macro results for ARM, AArch64, PowerPC/PowerPC64, and x86/x86_64. Assertions are intentionally absent; the file acts as a compile-and-execute smoke test over the public API surface.

## Dependencies
- `std_detect` crate with `#[macro_use]`.
- Nightly `stdsimd` feature.

## Integration Points
This file validates that the crate root, module routing, macro generation, feature enumeration, and architecture-specific backends are all wired together correctly.

## Risks
- Because the tests mostly print instead of asserting, regressions can pass unnoticed unless humans inspect the output or another test compares values more strictly.

## Test/Build Signals
The heavy `#[cfg]` use mirrors the supported runtime detection matrix. The file is a direct signal that the intended contract is “macro works and returns a boolean on the current host.”
