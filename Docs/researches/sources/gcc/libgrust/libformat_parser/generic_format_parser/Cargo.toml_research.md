# Research: sources/gcc/libgrust/libformat_parser/generic_format_parser/Cargo.toml

## Purpose
Manifest for the pure-Rust parser crate that implements the actual format-string parsing logic used by the FFI wrapper.

## Important APIs/Data Structures
Defines a minimal package and a single dependency on `unicode-xid` for Rust-identifier classification.

## Control Flow
Cargo resolves `unicode-xid`, then compiles this crate as the parser implementation consumed by the parent workspace.

## Dependencies
Depends on Cargo and the `unicode-xid` crate only.

## Integration Points
Integrates as the reusable parsing core behind `libformat_parser`, keeping parsing logic separate from FFI concerns.

## Risks
The manifest intentionally avoids unstable features, so introducing newer compiler requirements here would break the stable-toolchain goal documented in the code.

## Test/Build Signals
Build signals are limited to the simple dependency list; no tests or features are declared in the manifest.
