# Research: sources/gcc/libgrust/rustc-lib/core/benches/hash/sip.rs

## Purpose
SipHash performance and regression-style benchmark set covering strings, integers, keyed hashing, and fixed-size byte arrays.

## Important APIs/Data Structures
Defines helpers `hash_bytes`, `hash_with`, and `hash`, then a series of `#[bench]` functions with expected hash outputs for some string cases.

## Control Flow
Bench functions compute hashes through `SipHasher`, assert fixed results for representative strings, and measure throughput for primitive and byte-array inputs while populating `b.bytes`.

## Dependencies
Depends on deprecated `SipHasher` APIs in `core::hash`, the unstable `test` crate, and `black_box`.

## Integration Points
Integrates as a combined performance and correctness smoke test for the hashing implementation vendored into `core`.

## Risks
Because it uses deprecated APIs and fixed outputs, it is tightly coupled to specific hash behavior; intentional algorithm or seeding changes would require benchmark updates.

## Test/Build Signals
Build signals are the `#[bench]` functions, bytes accounting, and embedded assertions that act like lightweight regression checks.
