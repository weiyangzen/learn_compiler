# Research: sources/gcc/libgrust/libproc_macro_internal/tokenstream.h

## Purpose
Header declaring the C++ token-stream buffer layout and the extern C ABI operations used by Rust bridge code.

## Important APIs/Data Structures
Defines `TokenStream { data, size, capacity }`, methods `grow`, `push`, `clone`, `make_tokenstream` overloads, `drop`, and extern functions for create, push, parse, clone, and drop.

## Control Flow
The header specifies the ownership model and exported symbols while deferring actual behavior to `tokenstream.cc`.

## Dependencies
Depends on `<vector>`, `<string>`, `ffistring.h`, and a forward declaration of `TokenTree`.

## Integration Points
Integrates the central buffer type across C++ runtime parsing, Rust bridge ownership, and token-tree storage.

## Risks
The raw-pointer layout is ABI-critical, and the declaration uses the misspelled extern `TokenSream__push`, which must exactly match Rust-side expectations or link failures occur.

## Test/Build Signals
Build signals are the declared ABI hooks and raw-layout contract; there are no guards for deep-copy correctness.
