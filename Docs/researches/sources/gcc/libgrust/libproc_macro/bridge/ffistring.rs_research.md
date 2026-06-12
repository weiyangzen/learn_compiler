# Research: sources/gcc/libgrust/libproc_macro/bridge/ffistring.rs

## Purpose
Rust-side owner for UTF-8-ish strings crossing the proc-macro Rust and C++ boundary.

## Important APIs/Data Structures
Defines `FFIString`, extern constructors and destructors `FFIString__new` and `FFIString__drop`, plus `From<S>`, `Clone`, `Drop`, and `Display` implementations.

## Control Flow
Rust values convert into `FFIString` by calling the C++ allocator, clones round-trip through `to_string`, and drops delegate ownership release to the C++ side.

## Dependencies
Depends on the C ABI functions implemented in `libproc_macro_internal`, `std::ffi::c_uchar`, raw-slice conversion, and UTF-8 decoding via `from_utf8`.

## Integration Points
Integrates as the common text carrier used by identifiers, literals, and token-stream parsing across the Rust and C++ split.

## Risks
UTF-8 validation only happens in `Display`, so malformed bytes from the C++ side surface late; clone also allocates eagerly, which can hide ownership bugs under extra copying.

## Test/Build Signals
Build signals are the required extern symbols and Rust trait impls; no tests validate round-tripping here.
