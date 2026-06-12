# Research: sources/gcc/libgrust/libproc_macro_internal/ffistring.h

## Purpose
Header declaring the `FFIString` struct and the extern C functions that let Rust create and destroy bridge-owned strings.

## Important APIs/Data Structures
Defines `FFIString { data, len }`, methods for clone and conversion, and the ABI entrypoints `FFIString__new` and `FFIString__drop`.

## Control Flow
Control flow is declarative only; implementation lives in `ffistring.cc` and consumers call through the extern functions or helper methods.

## Dependencies
Depends on `<cstdint>`, `<string>`, and inclusion from both Rust-facing bridge sources and other C++ runtime files.

## Integration Points
Integrates as the canonical shared string layout for the entire proc-macro bridge ABI.

## Risks
Any field-order or type change is ABI-sensitive because Rust mirrors the struct with `repr(C)` and assumes exact layout compatibility.

## Test/Build Signals
Build signals are the declarations of exported symbols; there are no checks in the header itself.
