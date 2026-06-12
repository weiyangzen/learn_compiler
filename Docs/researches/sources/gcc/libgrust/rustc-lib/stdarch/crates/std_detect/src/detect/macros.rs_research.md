# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/macros.rs

## Purpose
This file defines the `features!` macro that generates most of the architecture-specific runtime detection surface in `std_detect`.

## Important APIs/Data Structures
The key API is the declarative macro `features!`. From one architecture declaration, it generates three major artifacts: the public `is_*_feature_detected!` macro, the internal `Feature` enum with one variant per feature string, and the `__is_feature_detected` module containing one predicate function per feature.

## Control Flow
Generated macro control flow is layered. Public macro arms map string literals to per-feature functions, handle aliases via `@BIND_FEATURE_NAME`, reject unsupported runtime-detection strings via `compile_error!`, normalize trailing commas, and reject unknown strings. Generated predicate functions first check `cfg!(target_feature = "...")`, then fall back to `$crate::detect::check_for(Feature::...)`, which routes into the cache/detection backend.

## Dependencies
This macro depends on the existence of `$crate::detect::check_for`, the internal `Feature` enum shape it generates, and optional `Feature::from_str` support when `std_detect_env_override` is enabled. It is consumed by all listed architecture declaration files under `detect/arch`.

## Integration Points
This is the central code generator for `std_detect`. Architecture files such as `arch/x86.rs` and `arch/aarch64.rs` are mostly declarative data fed into this macro, and consumer crates only see the public macros and generated predicate functions it emits.

## Risks
A bug here would affect every supported architecture because the macro is shared. The generated code also mixes public API, hidden internals, stability attributes, aliasing, and compile-error cases in one template, so small edits have broad blast radius. The optional `from_str` generation under `std_detect_env_override` also means feature-gated behavior can diverge subtly.

## Test/Build Signals
There are no local tests, but the macro’s structure is rich in intentional API signals: hidden/internal docs, stability propagation, alias support, and explicit unknown-feature diagnostics. Broad downstream compilation is effectively the validation strategy for this file.
