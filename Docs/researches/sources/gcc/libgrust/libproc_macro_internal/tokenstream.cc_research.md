# Research: sources/gcc/libgrust/libproc_macro_internal/tokenstream.cc

## Purpose
C++ owner and parser-dispatch implementation for proc-macro token streams, including growth, push, parse, clone, and drop operations plus the extern C ABI shims consumed by Rust.

## Important APIs/Data Structures
Implements `make_tokenstream` overloads, `grow`, `push`, `drop`, and exported functions like `TokenStream__new`, `TokenStream__with_capacity`, `TokenStream__from_string`, `TokenStream__clone`, and `TokenStream__drop`.

## Control Flow
Streams allocate an array of `TokenTree`, grow by allocating a larger array and `memcpy`ing elements, parse source strings via the registered hook, clone by copying the raw array, and drop by walking elements and dropping each token tree before freeing the array.

## Dependencies
Depends on `tokenstream.h`, `tokentree.h`, `registration.h`, and standard memory functions.

## Integration Points
Integrates as the owning buffer behind both the Rust bridge `TokenStream` and proc-macro runtime parse hooks.

## Risks
Shallow `memcpy` cloning of token trees is risky because nested payloads own heap allocations; without deep-copy semantics in every variant, clones can alias and double free. The exported push symbol is also misspelled as `TokenSream__push` in C++, making ABI consistency fragile.

## Test/Build Signals
Build signals are the full exported token-stream ABI surface; there are no tests for ownership or clone correctness.
