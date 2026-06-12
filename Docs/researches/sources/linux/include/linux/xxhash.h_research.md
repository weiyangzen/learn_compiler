# Research: sources/linux/include/linux/xxhash.h

## Purpose
This header declares the kernel interface to xxHash, a fast non-cryptographic hash suitable for checksums, hash tables, and data fingerprints where collision resistance is not a security boundary. It provides one-shot 32-bit and 64-bit functions, a word-size convenience wrapper, and a streaming 64-bit state API.

## Important APIs/Data Structures
`xxh32()` hashes a buffer with a 32-bit seed and returns a 32-bit hash. `xxh64()` hashes a buffer with a 64-bit seed and returns a 64-bit hash. `xxhash()` is an inline wrapper returning `unsigned long`; it dispatches to `xxh64()` when `BITS_PER_LONG == 64` and to `xxh32()` otherwise. `struct xxh64_state` is an externally allocatable but private streaming state containing total length, four accumulators, a four-word staging buffer, and current staged size. Streaming APIs are `xxh64_reset()`, `xxh64_update()`, and `xxh64_digest()`.

## Control Flow
One-shot callers pass a stable input pointer, byte length, and seed to `xxh32()` or `xxh64()` and receive the final digest immediately. Callers that do not require cross-architecture stable values can use `xxhash()` to select the faster native word-size implementation. Streaming callers initialize an `xxh64_state` with `xxh64_reset()`, feed any number of input chunks through `xxh64_update()`, and call `xxh64_digest()` whenever a current digest is needed; digesting does not end the stream.

## Dependencies
The header includes `linux/types.h` and relies on `size_t`, fixed-width integer types, and `BITS_PER_LONG` from the broader kernel type environment. Implementations are provided outside this header, so users link against the kernel xxhash library object selected by configuration.

## Integration Points
Kernel subsystems can embed `struct xxh64_state` in larger objects or allocate it on the stack without knowing the implementation internals. The API is useful for content hashing, deduplication hints, compression dictionaries, and other fast hash-table or fingerprint paths. The word-size wrapper integrates with code that wants speed on local machines rather than persistent portable hash values.

## Risks
xxHash is not cryptographic and must not be used for authentication, untrusted collision defense, or secret-dependent security decisions. `xxhash()` results differ between 32-bit and 64-bit builds, so persistent formats or network protocols should use `xxh32()` or `xxh64()` explicitly. The state structure is documented as private; direct member access can break if the implementation changes. Callers must ensure the input memory remains valid for the duration of each call and must handle any nonzero `xxh64_update()` error.

## Test/Build Signals
Build signals include 32-bit and 64-bit architectures to verify `xxhash()` dispatch and ABI sizing for embedded state. Runtime signals include known-answer tests for seeded one-shot hashes, chunked streaming equivalence to one-shot `xxh64()`, digest-after-partial-update behavior, zero-length inputs, unaligned input buffers, and error handling from `xxh64_update()`.
