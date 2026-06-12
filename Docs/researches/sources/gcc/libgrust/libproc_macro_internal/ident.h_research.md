# Research: sources/gcc/libgrust/libproc_macro_internal/ident.h

## Purpose
Header declaring the C++ `Ident` layout and the extern C entrypoints used by Rust to create, clone, and destroy identifiers.

## Important APIs/Data Structures
Defines `Ident { is_raw, value, span }`, helper factories, `clone`, `drop`, and ABI functions `Ident__new`, `Ident__new_raw`, `Ident__drop`, and `Ident__clone`.

## Control Flow
The header itself is declarative; implementations live in `ident.cc` and are called from Rust and other C++ runtime code.

## Dependencies
Depends on `span.h` and `ffistring.h`.

## Integration Points
Integrates the identifier ABI across the bridge, token-tree unions, and public Rust wrappers.

## Risks
As with other bridged structs, field layout is ABI-sensitive because Rust mirrors the struct directly with `repr(C)`.

## Test/Build Signals
Build signals are the presence of explicit ABI declarations; there are no compile-time guards for layout.
