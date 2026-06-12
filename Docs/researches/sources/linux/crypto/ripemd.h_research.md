# Research: sources/linux/crypto/ripemd.h

## Purpose
Defines the shared constants used by RIPEMD-family hash implementations in this directory, specifically the RIPEMD-160 digest and block sizes, the initial chaining values, and the per-round additive constants.

## Important APIs/data structures
There are no functions or structs. The file exports `RMD160_DIGEST_SIZE`, `RMD160_BLOCK_SIZE`, initial state words `RMD_H0` through `RMD_H4`, and round constants `RMD_K1` through `RMD_K9` behind a normal include guard.

## Control flow
This header has no runtime control flow. Consumers such as `rmd160.c` include it at compile time and bake the constants into their transform and initialization logic.

## Dependencies
It is standalone aside from basic preprocessor support. The values are specification-derived and are intentionally kept in a dedicated header so multiple RIPEMD variants can share them without duplicating magic numbers.

## Integration points
The primary integration point in this work item is `sources/linux/crypto/rmd160.c`, which uses the constants to initialize hash state and drive the dual-lane RIPEMD-160 compression schedule. Additional RIPEMD implementations could include the same header to stay numerically consistent.

## Risks
Because the file is tiny and declarative, the main risk is silent numerical drift: a single typo in an initial value or round constant would invalidate every dependent digest while still compiling cleanly. There is no internal redundancy or runtime checking to catch such errors automatically.

## Test/build signals
Build signals are simply successful inclusion in consumers. Runtime confidence comes indirectly from RIPEMD-160 test vectors matching the expected digests, since those vectors validate that these constants agree with the specification.
