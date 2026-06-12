# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-verify/build.rs

## Purpose
This build script registers `cargo:rerun-if-changed` directives for source files that the proc-macro-based verification depends on.

## Important APIs/Data Structures
- `main()`.
- Recursive `walk(root: &Path)`.

## Control Flow
`main` computes the repository root relative to `CARGO_MANIFEST_DIR`, prints it for diagnostics, and recursively walks `core_arch/src/x86`, `x86_64`, `arm`, and `aarch64`. For every `.rs` file found, it emits a `cargo:rerun-if-changed=` line so Cargo reruns builds when intrinsic definitions change.

## Dependencies
- Standard filesystem and path APIs.

## Integration Points
The proc-macro crate reads source files directly, so this build script keeps Cargo’s incremental model honest by tracking those external inputs.

## Risks
- It does not register MIPS paths even though the proc-macro exposes `mips_functions!`, so rerun behavior may be incomplete for that target subset.
- Diagnostic `eprintln!` output can be noisy but is useful when the path layout changes.

## Test/Build Signals
The set of walked directories directly encodes which source trees the verification crate expects to inspect.
