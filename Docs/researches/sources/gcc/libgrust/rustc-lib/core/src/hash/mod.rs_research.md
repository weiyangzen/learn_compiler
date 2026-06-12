# Research: sources/gcc/libgrust/rustc-lib/core/src/hash/mod.rs

## Purpose
This module defines the generic hashing interfaces in `core`: `Hash`, `Hasher`, `BuildHasher`, and `BuildHasherDefault`. It also exports legacy SipHash types and provides blanket and primitive implementations that establish standard hashing behavior for core types.

## Important APIs/data structures
- Re-exports:
  - `SipHasher`
  - hidden `SipHasher13`
- Traits:
  - `Hash`
  - `Hasher`
  - `BuildHasher`
- `pub struct BuildHasherDefault<H>(PhantomData<H>)`
- Macro/export module for derive `Hash`
- Internal `impls` module contains `Hash` impls for:
  - numeric primitives via `impl_write!`
  - `bool`, `char`, `str`, `!`
  - tuples up to arity 12
  - slices, references, raw pointers

## Control flow
- `Hash::hash_slice` defaults to iterating elements and hashing each.
- `Hasher` defines `finish` and raw `write`, then supplies default integer writers via native-endian byte conversion.
- `BuildHasherDefault<H>` creates new hashers with `H::default()`.
- Primitive `Hash` impls either call specialized `Hasher::write_*` methods or, for slices, reinterpret contiguous primitive arrays as bytes.
- `str` hashing writes bytes then appends `0xff` as a delimiter.
- Raw pointer hashing distinguishes thin versus fat pointers by size and hashes either one or two `usize` words.

## Dependencies
- `crate::fmt`
- `crate::marker`
- sibling `mod sip`
- `crate::mem` and `crate::slice` inside the internal impl module

## Integration points
- Forms the standard trait layer consumed by hash maps/sets and custom hashers.
- `BuildHasher` is the library-side contract that collection types use to obtain independent hasher instances.
- The derive macro export integrates with compiler derive support.
- `SipHasher` is retained for compatibility even though the docs direct users toward `DefaultHasher` in `std`.

## Risks
- Hash/Eq coherence is purely documented, not enforced; incorrect custom impls can break hash table behavior.
- Native-endian integer writes mean hash byte streams are platform-dependent by default.
- Unsafe slice-to-byte reinterpretation in primitive slice hashing assumes no padding and exact layout.
- Fat pointer hashing relies on a `(usize, usize)` representation assumption explicitly justified as safe only because `std` and `rustc` are kept in sync.

## Test/build signals
- Stable traits date back to `1.0.0` and `1.7.0`, showing deep compatibility requirements.
- The file is a mix of public traits, compiler-built-in derive export, and unsafe internal impls, so regression testing must cover both API semantics and layout assumptions.
