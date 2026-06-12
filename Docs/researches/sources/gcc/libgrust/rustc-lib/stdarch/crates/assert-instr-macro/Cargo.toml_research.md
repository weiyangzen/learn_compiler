# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/assert-instr-macro/Cargo.toml

## Purpose
Declares the `assert-instr-macro` procedural macro crate used by `stdarch` tests to assert generated machine instructions.

## Important APIs/data structures
- Package metadata: name `assert-instr-macro`, version `0.1.0`
- `[lib] proc-macro = true`, `test = false`
- Dependencies: `proc-macro2`, `quote`, `syn` with `full` feature

## Control flow
No runtime control flow. Cargo uses this manifest to compile the crate as a procedural macro.

## Dependencies
- Directly depends on the standard Rust procedural-macro parsing and quoting stack.

## Integration points
- Builds the proc-macro crate consumed by `stdarch` intrinsic tests through `#[assert_instr(...)]`.
- `test = false` indicates the crate itself is infrastructure rather than a target for conventional unit tests.

## Risks
- Macro crates are sensitive to `syn` AST changes and compiler/proc-macro behavior.
- Disabling crate tests means correctness is primarily validated by downstream consumers.

## Test/build signals
- Successful proc-macro compilation is required for codegen-assertion tests across `stdarch`.
