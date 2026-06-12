# Research: sources/gcc/libgrust/rustc-lib/stdarch/vendor.yml

## Purpose
This file records vendored external artifacts that the `stdarch` subtree depends on for verification.

## Important APIs/Data Structures
- Two list entries:
- `crates/stdarch-verify/arm-intrinsics.html`
- `crates/stdarch-verify/x86-intel.xml`

## Control Flow
The file is static declarative metadata. It enumerates vendor-sourced reference files that should be tracked as vendored inputs.

## Dependencies
- Consumed by repository tooling or policy, not by Rust runtime code.

## Integration Points
The listed files are used directly by `stdarch-verify/tests/arm.rs` and `stdarch-verify/tests/x86-intel.rs`, so this metadata documents the provenance of those verification inputs.

## Risks
- If the vendor snapshots change without updating this manifest, provenance tracking becomes inaccurate.

## Test/Build Signals
This is a maintenance/build-input signal: verification depends on externally sourced reference datasets, and this file names them explicitly.
