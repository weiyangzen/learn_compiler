# Research: sources/icecream/client/md5.c

## Purpose
This file provides a standalone MD5 implementation used by the Icecream client to hash build artifacts, most notably in repeated remote compilation verification. It is a vendored, RFC 1321-derived implementation rather than an Icecream-specific algorithm.

## Important APIs/Data Structures
The public entry points are `md5_init()`, `md5_append()`, and `md5_finish()`, all operating on `md5_state_t` from `md5.h`. Internally, `md5_process()` implements the four MD5 rounds with precomputed `T1..T64` constants and endian-aware block decoding.

## Control Flow
`md5_init()` seeds the standard initial digest state, `md5_append()` updates bit counts and feeds partial/full 64-byte blocks into `md5_process()`, and `md5_finish()` appends MD5 padding plus the original bit length before serializing the final 16-byte digest. When compiled with `-DTEST`, the file also exposes a self-contained test `main()` that prints canonical digests for the RFC sample vectors.

## Dependencies
The implementation only depends on `md5.h` and `string.h`, which keeps it portable and easy to embed. It avoids any project-specific types beyond the typedefs from the companion header.

## Integration Points
`client/remote.cpp` uses this implementation to compute hashes of object files when Icecream repeats a build across multiple hosts to detect non-deterministic or incorrect remote output. Because the API is C-compatible, the file can also be consumed by C++ compilation units without wrappers beyond `extern "C"` in the header.

## Risks
MD5 is cryptographically obsolete, but here it is used as a cheap content fingerprint rather than a security primitive; collision risk is still theoretically present if it were ever repurposed beyond equality checking. As vendored code, it may also diverge from system implementations and inherits any maintenance burden locally.

## Test/Build Signals
The `#ifdef TEST` harness is the main direct signal that the implementation can be validated independently. There are no project-specific build hooks in this file, so integration confidence mainly comes from successful repeated-build comparisons in `remote.cpp`.
