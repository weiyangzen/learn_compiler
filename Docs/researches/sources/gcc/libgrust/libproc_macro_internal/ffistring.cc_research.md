# Research: sources/gcc/libgrust/libproc_macro_internal/ffistring.cc

## Purpose
C++ implementation of owned string allocation, cloning, conversion, and deletion for the proc-macro bridge ABI.

## Important APIs/Data Structures
Implements `FFIString::drop`, `make_ffistring` overloads, `clone`, and `to_string` using raw `unsigned char` buffers.

## Control Flow
Construction allocates a new byte buffer and copies input bytes, `clone` duplicates the existing buffer, `drop` frees it, and `to_string` wraps the raw bytes as `std::string`.

## Dependencies
Depends on `ffistring.h`, `<cstring>`, and the bridge ABI expected by Rust.

## Integration Points
Integrates with every Rust bridge type that carries textual data such as identifiers, literals, and parsed token streams.

## Risks
The implementation treats the payload as raw bytes and comments acknowledge incomplete UTF-8 awareness; length and allocation bugs would affect nearly every proc-macro bridge object.

## Test/Build Signals
Build signals are the exported C ABI symbols declared in the header; there are no unit tests.
