# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/tests/cpu-detection.rs

## Purpose
This file is a smoke test that exercises the x86/x86_64 runtime CPU-feature detection macros and prints the detected state of a large set of SIMD and ISA extensions.

## Important APIs/Data Structures
The key API is repeated use of the exported macro `is_x86_feature_detected!`. There are no custom data structures; the file is a single `#[test] fn x86_all()` behind x86/x86_64 cfg gates.

## Control Flow
When compiled on x86 or x86_64, the test executes linearly through a series of `println!` calls, one per feature string. There are no assertions, so the goal is observability and macro-expansion coverage rather than pass/fail validation of any specific feature state.

## Dependencies
The file depends on `std_detect` via `#[macro_use] extern crate std_detect;` and requires the unstable `stdsimd` feature. It also depends on the target architecture cfg to compile the body at all.

## Integration Points
This test ties the `core_arch` test suite to the `std_detect` crate and validates that feature strings accepted by `std_detect/src/detect/arch/x86.rs` can be invoked from a consumer crate. It is effectively a cross-crate integration sample.

## Risks
Because the test only prints and never asserts, it can miss semantic regressions in detection logic. It is also architecture-conditional, so non-x86 CI provides no coverage. Feature-name drift between this file and the detection macro definitions would surface as compilation errors rather than failed assertions.

## Test/Build Signals
The presence of `#![feature(stdsimd)]` shows this test is intended for nightly or similarly configured builds. Successful compilation on x86/x86_64 is the strongest signal, because it proves the macro accepts the listed feature names; runtime output is informational.
