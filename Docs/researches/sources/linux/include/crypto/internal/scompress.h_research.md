# Research: sources/linux/include/crypto/internal/scompress.h

## Purpose
This internal header defines the synchronous compression transform type and registration helpers used by scomp algorithms.

## Important APIs and Data Structures
`struct crypto_scomp` wraps a crypto transform plus a per-transform scratch allocation. `struct scomp_alg` declares alloc/free context callbacks and compress/decompress callbacks along with algorithm metadata. Inline helpers convert between tfm, scomp, and algorithm structures and invoke operations.

## Control Flow
Providers register scomp algorithms. Allocation creates a transform and algorithm-specific context. Callers invoke `crypto_scomp_compress()` or `crypto_scomp_decompress()` with source and destination buffers and lengths, then free the transform through `crypto_free_scomp()`.

## Dependencies
The header depends on internal acomp definitions because synchronous compression interoperates with the broader compression crypto framework.

## Integration Points
Compression libraries and acomp wrappers can use scomp for synchronous buffer-oriented compression. Algorithm providers expose simple compression primitives through this registration layer.

## Risks
Destination length is in/out state, so callers and providers must update it consistently. Context allocation/free must match algorithm expectations. Compression errors must not leave callers believing partial output is valid.

## Test and Build Signals
Signals include compression/decompression round trips, insufficient-output-buffer errors, algorithm registration/unregistration tests, and builds of scomp-backed compression providers.
