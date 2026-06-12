# Research: sources/gcc/libgrust/libformat_parser/Cargo.lock

## Purpose
Pinned Cargo resolution for the `libformat_parser` workspace so GCC can build the Rust parser offline with deterministic dependency versions.

## Important APIs/Data Structures
Records the exact packages and checksums for `libc 0.2.152`, `unicode-xid 0.2.4`, the local `generic_format_parser`, and the root `libformat_parser` crate.

## Control Flow
Cargo reads this file before compilation, resolves the workspace graph, and reuses the locked versions rather than consulting the network.

## Dependencies
Depends on Cargo’s lockfile format version 3 and the vendored crates that satisfy the locked versions.

## Integration Points
Integrates with `Makefile.am` and GCC’s offline build policy by making `cargo build --offline` reproducible.

## Risks
If the vendored crates or local manifests drift from the lockfile, offline builds fail or silently stop being reproducible across environments.

## Test/Build Signals
Build signals are the locked versions and checksums; there are no tests or code paths in the file itself.
