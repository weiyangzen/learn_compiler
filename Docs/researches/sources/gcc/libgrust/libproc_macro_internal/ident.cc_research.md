# Research: sources/gcc/libgrust/libproc_macro_internal/ident.cc

## Purpose
C++ implementation for identifier construction, cloning, and teardown, plus the extern C functions consumed by the Rust bridge.

## Important APIs/Data Structures
Defines the ABI shims `Ident__new`, `Ident__new_raw`, `Ident__drop`, `Ident__clone` and the underlying `Ident` helpers.

## Control Flow
Extern calls forward to `Ident::make_ident`, cloning duplicates the internal `FFIString`, and dropping releases the identifier string payload.

## Dependencies
Depends on `ident.h`, `ffistring.h`, and standard string conversion.

## Integration Points
Integrates with Rust-side `bridge::ident::Ident` construction and token-tree storage.

## Risks
Ownership is simple but fully manual; any shallow copy of `Ident` that bypasses `clone` can alias the same `FFIString` buffer and cause double free on drop.

## Test/Build Signals
Build signals are the exported C ABI entrypoints and successful linkage with `ffistring` support.
