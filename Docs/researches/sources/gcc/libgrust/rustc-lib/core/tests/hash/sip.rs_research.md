# Research: sources/gcc/libgrust/rustc-lib/core/tests/hash/sip.rs

## Purpose
This file validates the concrete SipHash implementations used by core hashing. It checks `SipHasher13` and `SipHasher` against fixed reference vectors, then adds behavioral regression tests for integer width handling, byte preservation, concatenation boundaries, and short-write helper methods.

## Important APIs and Data Structures
`Bytes<'a>` is a wrapper whose `Hash` impl writes raw bytes without the usual slice-length prefix, letting the tests compare directly against SipHash reference outputs. `u8to64_le!` reconstructs little-endian `u64` values from byte arrays. The main APIs are `SipHasher`, `SipHasher13`, `Hasher::write`, `Hasher::write_usize`, and `finish`.

## Control Flow
The two large vector tests iterate from message lengths `0..64`, recompute the expected hash from official-looking byte tables, and compare one-shot hashing with incremental state updates. Follow-up tests branch on `target_pointer_width` to verify `usize` hashing differences, perturb individual bytes to ensure none are ignored, compare tuple and sliced-aggregate hashes to catch concatenation aliasing, and finally confirm that `write_usize` matches raw-byte writes.

## Dependencies
The file uses `core::hash::{Hash, Hasher, SipHasher, SipHasher13}` plus `core::{mem, slice}` for raw-byte conversion. `#![allow(deprecated)]` reflects that these SipHash types are legacy interfaces in the test suite.

## Integration Points
This file is compiled through [`hash/mod.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/hash/mod.rs), not directly from `lib.rs`. Its low-level algorithm checks complement the trait-level coverage in the parent module.

## Risks
Reference-vector tests are strict and will fail on any algorithm or seed-contract drift. Several checks are intentionally target-sensitive: `usize` behavior differs on 32-bit vs 64-bit platforms, and raw memory writes assume native little-endian byte interpretation through `slice::from_raw_parts`.

## Test/Build Signals
Signals are all `#[test]` functions, with duplicated `test_hash_usize` names split by `#[cfg(target_pointer_width = "...")]`. Build success requires deprecated SipHash APIs to remain available in this test configuration.
