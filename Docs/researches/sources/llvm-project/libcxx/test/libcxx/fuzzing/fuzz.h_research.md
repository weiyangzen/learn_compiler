# Research: sources/llvm-project/libcxx/test/libcxx/fuzzing/fuzz.h

## Purpose
Defines shared helpers for libc++ fuzz-style algorithm tests, including payload-carrying byte values and a fallback `main` for lit execution outside OSS-Fuzz.

## Important APIs/Data Structures
Important data structures are `ByteWithPayload`, its comparison functors (`key_less`, `payload_less`, `total_less`), custom `swap`, and two `fast_is_permutation` overloads for payload and raw-byte inputs.

## Control Flow
When `LIBCPP_OSS_FUZZ` is not defined, the header supplies `main`, feeds a fixed corpus of byte strings to `LLVMFuzzerTestOneInput`, and asserts every invocation returns zero. Under OSS-Fuzz, the external fuzzing runtime supplies `main`.

## Dependencies
Depends on `<cassert>`, `<cstddef>`, `<cstdint>`, `<cstring>`, `<iterator>`, `<type_traits>`, `<utility>` and on each including `.pass.cpp` file defining `LLVMFuzzerTestOneInput`.

## Integration Points
This header bridges normal lit tests and OSS-Fuzz entry points so the same fuzz target can be smoke-tested in libc++ CI.

## Risks
The fast permutation helper is approximate for payload sums and is designed for speed, so it should not be mistaken for a full equality proof. Any including file must avoid conflicting `main` definitions and must return zero from the fuzz entry point.

## Test/Build Signals
No explicit lit directive was extracted from the file; integration depends on inclusion by nearby tests or harness code.
