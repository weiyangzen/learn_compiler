# Research: sources/linux/crypto/scompress.c

## Purpose
Implements the synchronous compression crypto type (`scomp`) and its bridge to the async compression API (`acomp`). It manages algorithm registration, per-transform stream allocation, per-CPU scratch pages for SG-backed inputs, reporting hooks, and the request path that adapts virtual or scatterlist buffers into codec calls.

## Important APIs/data structures
`struct scomp_scratch` stores a per-CPU page-backed temporary input buffer protected by a spinlock. The file defines the `crypto_scomp_type`, tracks global scratch allocation users with `scomp_lock` and `scomp_scratch_users`, and exports registration helpers such as `crypto_register_scomp()` and `crypto_unregister_scomp()`. Request execution is centered in `scomp_acomp_comp_decomp()`, with direction-specific wrappers for compress and decompress.

## Control flow
Transform initialization allocates async-compression stream context and lazily ensures at least one scratch page exists. For async requests, `scomp_acomp_comp_decomp()` validates source and destination presence, maps SG or virtual buffers directly when possible, falls back to a per-CPU scratch copy when the source SG cannot be accessed linearly, locks a codec stream, invokes `crypto_scomp_compress()` or `crypto_scomp_decompress()`, updates `req->dlen`, and unmaps pages as needed. Background work allocates additional per-CPU scratch pages on demand when CPUs first need them.

## Dependencies
Depends on the internal synchronous compression API, the async compression infrastructure in `compress.h`, scatterwalk copying utilities, workqueues, cpumasks, and highmem page mapping helpers. Concrete codecs such as `lz4`, `lzo`, and `lzo-rle` plug in through the `scomp_alg` descriptor prepared here.

## Integration points
This file is the hub for every compression algorithm in the directory that registers as `scomp`. It supplies the algorithm type that `/proc/crypto` and netlink reporting see, and it lets async compression users access otherwise synchronous codecs without each codec having to implement SG walking and stream locking itself.

## Risks
The SG adaptation path is subtle: page-boundary calculations, highmem mapping rules, scratch-page lifetime, and stream locking all need to stay correct under concurrency. Because scratch allocation is global and lazy, unusual CPU hotplug or memory-pressure conditions can expose edge cases. As infrastructure, regressions here would impact multiple codecs at once.

## Test/build signals
Build-time confidence comes from successful registration of the `scomp` type and exported helpers. Runtime validation should cover virtual and scatterlist requests, direct-mapped and scratch-buffer paths, concurrent use across CPUs, and clean algorithm registration/unregistration for codecs such as `lz4` and `lzo`.
