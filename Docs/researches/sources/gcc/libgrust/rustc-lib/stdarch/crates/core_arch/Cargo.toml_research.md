# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/Cargo.toml

## Purpose
Declares the `core_arch` crate, the `stdarch` component that provides architecture-specific intrinsic bindings for `core::arch`.

## Important APIs/data structures
- Package metadata: version `0.1.5`, description, repository, categories, keywords
- `build = "build.rs"`, `edition = "2018"`
- Badges describing project maintenance state
- `dev-dependencies`: `stdarch-test` and `std_detect`

## Control flow
No runtime control flow; Cargo uses this manifest to build the library and its test dependencies.

## Dependencies
- Build-time dependency on the sibling `build.rs`
- Test/development dependencies on local workspace crates `stdarch-test` and `std_detect`

## Integration points
- Core manifest for the architecture intrinsic implementation consumed by the workspace, docs script, and CI.
- Dev dependencies indicate tests depend on runtime CPU-feature detection and instruction-assertion infrastructure.

## Risks
- Metadata itself is low risk, but path-based dev dependencies assume stable workspace layout.
- The crate’s public positioning as `core::arch`-style intrinsics means downstream compatibility pressure is high.

## Test/build signals
- Successful manifest resolution is prerequisite for almost every `stdarch` CI path.
- Dev dependency wiring is especially important for intrinsic test execution.
