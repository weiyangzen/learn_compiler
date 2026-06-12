# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-verify/Cargo.toml

## Purpose
This manifest defines `stdarch-verify`, a proc-macro crate plus test suite used to introspect intrinsic definitions and compare them against vendor reference data.

## Important APIs/Data Structures
- Proc-macro dependencies: `proc-macro2`, `quote`, `syn`.
- `proc-macro = true`, `test = false` on the library target.
- Dev dependencies: `serde`, `serde-xml-rs`, and `html5ever`.

## Control Flow
The manifest separates the lightweight proc-macro extraction library from heavier dev-only verification tooling used by the tests that parse XML, HTML, and header files.

## Dependencies
- Token/parsing crates for the proc-macro.
- Serialization and HTML/XML parsing only in tests.

## Integration Points
Other crates call macros like `x86_functions!`, `arm_functions!`, and `mips_functions!` from this crate. The test targets under `tests/` use those macros to validate the `core_arch` API against external specs.

## Risks
- The verification workflow depends on vendor snapshot files and parser compatibility.

## Test/Build Signals
`proc-macro = true` with explicit dev dependencies signals that verification is built around source introspection rather than runtime behavior.
