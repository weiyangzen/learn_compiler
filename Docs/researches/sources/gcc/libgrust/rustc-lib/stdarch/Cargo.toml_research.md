# Research: sources/gcc/libgrust/rustc-lib/stdarch/Cargo.toml

## Purpose
Defines the `stdarch` workspace membership and shared release/bench profile settings.

## Important APIs/data structures
- `[workspace] members`: `crates/stdarch-verify`, `crates/core_arch`, `crates/std_detect`, `crates/stdarch-gen`, `examples/`
- `exclude`: `crates/wasm-assert-instr-tests`
- `[profile.release]` and `[profile.bench]` with `debug`, `opt-level = 3`, and `incremental = true`

## Control flow
There is no runtime control flow. Cargo uses this manifest to resolve the workspace graph and build profiles.

## Dependencies
- Cargo workspace semantics
- Subcrate manifests listed in `members`

## Integration points
- Serves as the root manifest consumed by CI scripts and local `cargo` commands.
- The excluded wasm assertion tests indicate special handling outside the normal workspace path.

## Risks
- Workspace membership drift can break CI scripts that assume these crate paths.
- Enabling incremental and debug info in optimized profiles is a deliberate tradeoff that may affect artifact size and build behavior.

## Test/build signals
- Successful workspace resolution and shared profile usage are the main signals.
- CI commands like `cargo build --all` depend directly on this manifest.
