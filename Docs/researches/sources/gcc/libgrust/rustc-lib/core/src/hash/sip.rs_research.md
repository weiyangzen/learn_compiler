# Research: sources/gcc/libgrust/rustc-lib/core/src/hash/sip.rs

## Purpose
This file contains the deprecated SipHash implementations backing `core`’s legacy hasher exports: SipHash 1-3 (`SipHasher13`) and SipHash 2-4 (`SipHasher`/internal `SipHasher24`). It provides keyed streaming hashing over byte input.

## Important APIs/data structures
- Public/deprecated types:
  - `pub struct SipHasher13`
  - `pub struct SipHasher`
- Internal types:
  - `struct SipHasher24`
  - `struct Hasher<S: Sip>`
  - `struct State { v0, v2, v1, v3 }`
  - `trait Sip`
  - round marker types `Sip13Rounds`, `Sip24Rounds`
- Constructors:
  - `new()`
  - `new_with_keys(key0, key1)`
- Macros/helpers:
  - `compress!`
  - `load_int_le!`
  - `unsafe fn u8to64_le`

## Control flow
- `Hasher::new_with_keys` initializes state and calls `reset`.
- `reset` seeds state words from keys and SipHash constants.
- `write(&mut self, msg)`:
  - merges any buffered tail bytes,
  - processes full 8-byte chunks with LE loads and compression rounds,
  - stores leftover bytes in `tail`/`ntail`.
- `finish(&self)` clones state, mixes in total length and buffered tail, performs finalization rounds, and XORs state words for the output hash.
- `Sip13Rounds` and `Sip24Rounds` supply the per-block and final round counts.

## Dependencies
- `crate::cmp`
- `crate::marker::PhantomData`
- `crate::mem`
- `crate::ptr`
- Implements `super::Hasher`

## Integration points
- Exported via `hash/mod.rs` for compatibility.
- `Hasher<S>` is generic over round schedule, letting one implementation support both SipHash variants.
- Although deprecated publicly, the code still serves as the behavior source for those legacy types.

## Risks
- This file uses unchecked indexing, raw pointer copies, and endian-sensitive loading for performance.
- The comment notes that optimized integer-specific hashing methods are intentionally omitted, so performance characteristics differ from more specialized hashers.
- The types are deprecated; future maintenance attention may be lower, but compatibility still matters for existing code.

## Test/build signals
- Deprecated status is explicit, but `#[stable]` on `SipHasher` means old code still compiles against it.
- Algorithm comments and clear state machine structure suggest verification against known SipHash vectors is the key external test signal.
