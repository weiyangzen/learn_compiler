# Research: sources/gcc/libgrust/libformat_parser/Cargo.toml

## Purpose
Manifest for the FFI-facing format-parser crate that wraps the internal parser and exposes both a static library and a small test binary.

## Important APIs/Data Structures
Declares the workspace member `generic_format_parser`, dependencies on `libc` and the local parser crate, library crate-types `staticlib` and `rlib`, and the `format_parser_test` binary target.

## Control Flow
Cargo loads the manifest, builds the workspace member first, then compiles the root library and optional binary with the specified crate types.

## Dependencies
Depends on Cargo, the sibling `generic_format_parser` crate, and the `libc` crate.

## Integration Points
Integrates Rust parser code into GCC by producing archive-friendly artifacts and a local CLI harness for inspection.

## Risks
Crate-type choices are build-system sensitive; changing them would affect linker expectations in the surrounding GCC build.

## Test/Build Signals
Build signals include the explicit binary target and offline-compatible dependency graph; there are no manifest-defined tests or features.
