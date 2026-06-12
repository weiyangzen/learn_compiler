# Research: sources/gcc/libgrust/rustc-lib/core/Cargo.toml

## Purpose
Manifest for the vendored `core` crate subtree, including custom test and bench entrypoints used in this GCC libgrust copy.

## Important APIs/Data Structures
Declares the `core` package, disables default auto-tests and auto-benches, adds explicit `coretests` and `corebenches` targets, depends on `rand` for development, and exposes the `panic_immediate_abort` feature.

## Control Flow
Cargo loads the manifest, builds the library without default bench/test harnesses, and uses the explicit target files for tests and benches.

## Dependencies
Depends on Cargo and the unstable/standard testing setup expected by the Rust project’s library suite.

## Integration Points
Integrates the vendored `core` sources with the Rust project’s explicit test and benchmark harness layout instead of Cargo defaults.

## Risks
Because this is a forked vendored copy, manifest drift from upstream test harness assumptions can break benches or hide missing targets.

## Test/Build Signals
Build signals are explicit `[[test]]` and `[[bench]]` targets plus a known dev-dependency; tests and benches are opt-in through those files.
