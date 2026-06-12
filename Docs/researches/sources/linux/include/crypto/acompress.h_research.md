# Research: sources/linux/include/crypto/acompress.h

## Purpose
Defines the asynchronous compression crypto API, including compression request layout, virtual/scatterlist/folio buffer selectors, transform allocation, request allocation/freeing, parameter setup, and compress/decompress dispatch.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_ACOMP_H`, `CRYPTO_ACOMP_REQ_SRC_VIRT`, `CRYPTO_ACOMP_REQ_SRC_NONDMA`, `CRYPTO_ACOMP_REQ_DST_VIRT`, `CRYPTO_ACOMP_REQ_DST_NONDMA`, `CRYPTO_ACOMP_REQ_PRIVATE`, `CRYPTO_ACOMP_DST_MAX`, `MAX_SYNC_COMP_REQSIZE`, `ACOMP_REQUEST_ON_STACK`, `ACOMP_REQUEST_CLONE`, `COMP_ALG_COMMON`, `acomp_request_alloc_noprof`, `acomp_request_alloc_noprof_0`, `acomp_request_alloc_noprof_1`. Important data structures/types include `acomp_req`, `folio`, `acomp_req_chain`, `crypto_acomp`, `comp_alg_common`. Important callable APIs include `acomp_request_on_stack_init`, `crypto_alloc_acomp`, `crypto_alloc_acomp_node`, `crypto_acomp_tfm`, `__crypto_comp_alg_common`, `__crypto_acomp_tfm`, `crypto_comp_alg_common`, `crypto_acomp_reqsize`, `acomp_request_set_tfm`, `acomp_is_async`, `crypto_acomp_reqtfm`, `crypto_free_acomp`, `crypto_has_acomp`, `crypto_acomp_alg_name`, `crypto_acomp_driver_name`, `acomp_request_alloc_extra_noprof`.

## Control Flow
Callers allocate a `crypto_acomp`, allocate or stack-initialize an `acomp_req`, bind source and destination with helper setters, optionally install a callback, and call `crypto_acomp_compress()` or `crypto_acomp_decompress()`. The helpers mark whether buffers are scatterlists, virtual addresses, non-DMA memory, or folios.

## Dependencies
Direct includes are `linux/atomic.h`, `linux/args.h`, `linux/compiler_types.h`, `linux/container_of.h`, `linux/crypto.h`, `linux/err.h`, `linux/scatterlist.h`, `linux/slab.h`, `linux/spinlock_types.h`, `linux/types.h`.

## Integration Points
Compression algorithms registered under `CRYPTO_ALG_TYPE_ACOMPRESS`, synchronous fallback paths, zswap/zram-like users, and scatterlist/folio memory management.

## Risks
Length ownership is subtle: `dlen` is both capacity and produced length. Wrong private flags or DMA suitability can corrupt memory or bypass required bounce handling.

## Test/Build Signals
Builds should cover async and sync compression users. Runtime signals include correct output lengths, callback completion, and compression selftests.
