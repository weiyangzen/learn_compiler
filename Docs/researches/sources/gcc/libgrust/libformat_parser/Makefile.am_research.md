# Research: sources/gcc/libgrust/libformat_parser/Makefile.am

## Purpose
Automake recipe that delegates actual compilation of `libformat_parser` to Cargo and treats the Rust-produced archive as the build product.

## Important APIs/Data Structures
Defines `LIBFORMAT_PARSER`, `RUST_BUILD_DIR`, an `all-local` target, and a custom rule that invokes `cargo build --offline --target-dir $(RUST_BUILD_DIR)`.

## Control Flow
Automake enters the directory, considers the Rust sources and manifest as dependencies, then shells into Cargo to emit `debug/liblibformat_parser.a` inside the build tree.

## Dependencies
Depends on Automake variables, Cargo, and the Rust manifest and sources in this directory.

## Integration Points
Integrates Rust compilation into the GCC make graph without reimplementing Cargo’s dependency logic.

## Risks
The dependency list only mentions `src/*.rs` and the root manifest, so changes in deeper workspace files can be missed by make-level incremental rebuild logic.

## Test/Build Signals
Build signals are strong: the only artifact is the Rust static library, and the build is forced offline to match GCC’s vendoring assumptions.
