# Research: sources/linux/include/linux/siphash.h

## Purpose
`siphash.h` declares Linux's SipHash and HalfSipHash interfaces for keyed hashing. SipHash2-4 is described as a secure short-input PRF, while HalfSipHash1-3 and SipHash1-3 variants are noted as suitable only for hashtable use where full PRF strength is not required.

## Important APIs/data structures
- `siphash_key_t` stores two 64-bit key words, and `siphash_aligned_key_t` provides a 16-byte aligned key type.
- `siphash_key_is_zero()` checks whether both key words are zero.
- Generic functions include `siphash()`, `__siphash_aligned()`, and `__siphash_unaligned()`.
- Fixed-arity helpers hash one to four `u64` values and one to four `u32` values, with two/four `u32` helpers packing values into `u64` calls.
- `hsiphash_key_t` stores two `unsigned long` key words for HalfSipHash, with generic and fixed-arity helpers returning 32-bit hashes.
- `SIPHASH_PERMUTATION` and `HSIPHASH_PERMUTATION` expose raw permutation macros with comments warning against direct use.

## Control flow
The inline `siphash()` and `hsiphash()` helpers choose the unaligned implementation when efficient unaligned access is enabled or when the pointer is not aligned to the algorithm's required alignment; otherwise they use aligned helpers. The aligned helpers optimize compile-time constant lengths by dispatching to fixed-arity functions for common 4/8/16/24/32 byte SipHash inputs and 4/8/12/16 byte HalfSipHash inputs.

## Dependencies
The header includes kernel types and generic kernel helpers. It uses endian conversion helpers, alignment checks, rotate operations, `IS_ENABLED(CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS)`, and fixed-width integer types.

## Integration points
This file is used by hash tables and security-sensitive keyed hashing sites that need stable keyed hashing over short inputs. Callers supply secret keys and choose between 64-bit SipHash and 32-bit HalfSipHash based on security and table requirements.

## Risks
The header explicitly warns that HalfSipHash/SipHash1-3 are insecure PRFs and should be limited to hashtable-style use. Zero keys defeat keyed-hash protections; `siphash_key_is_zero()` helps detect uninitialized keys. The aligned/unaligned selection is architecture-sensitive. Raw permutation macros are footguns if used outside the intended implementations.

## Test/build signals
Build signals include architectures with and without efficient unaligned access. Runtime or unit tests should compare known test vectors for generic, aligned, unaligned, and fixed-arity paths; verify endian behavior; check zero-key detection; and exercise compile-time constant length optimizations.
