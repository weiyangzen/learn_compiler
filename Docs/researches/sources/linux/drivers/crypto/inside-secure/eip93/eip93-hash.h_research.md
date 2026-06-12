# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-hash.h

## Purpose
- Defines the transform and request context structures for EIP93 hash/HMAC operations and exposes the hash algorithm template symbols.
- Encodes the memory layout constraints needed for DMA-safe embedded SA records and staging buffers.

## Important APIs/Data Structures
- `struct eip93_hash_ctx` stores the device pointer, algorithm flags, and precomputed `ipad`/`opad` buffers used by HMAC variants.
- `struct eip93_hash_reqctx` embeds aligned `sa_record`, `sa_record_hmac`, and `sa_state` objects, plus DMA addresses, request-progress flags, a 64-byte cache buffer, and a list of queued full blocks.
- `struct mkt_hash_block` represents one queued 64-byte block awaiting hardware submission.
- `struct eip93_hash_export_state` is the serialized incremental-hash state used by `export` and `import`.
- Declares `eip93_hash_handle_result()` and the eight plain-hash/HMAC template symbols.

## Control Flow
- The structures here define the lifecycle used in `eip93-hash.c`: `init` seeds `eip93_hash_reqctx`, `update` appends to `data` or `blocks`, and `final` reads the digest back from the embedded `sa_state`.
- Export/import operations copy between `eip93_hash_reqctx` and `eip93_hash_export_state`, preserving both hash state words and any buffered partial block.

## Dependencies
- Includes `<crypto/sha2.h>` for block-size and digest-size constants and pulls in EIP93 core and register definitions through `eip93-main.h` and `eip93-regs.h`.
- The embedded DMA alignment annotations assume Linux crypto DMA alignment semantics remain compatible with `CRYPTO_DMA_ALIGN`.

## Integration Points
- Shared by `eip93-hash.c` and `eip93-common.c`; the latter reaches into `struct eip93_hash_reqctx` during HMAC precomputation to force partial-hash behavior.
- The exported algorithm template declarations feed directly into `eip93-main.c` registration.

## Risks
- The comment explicitly notes that placement of the embedded SA structures is important for DMA alignment, so field reordering here is a correctness risk rather than a cosmetic one.
- `opad` is sized to `SHA256_DIGEST_SIZE` in `eip93_hash_ctx`, which matches the supported algorithms in this EIP93 driver but would be insufficient if wider digests were added later without redesign.

## Test/Build Signals
- Build correctness depends on all users agreeing on these exact layouts, especially the DMA-aligned embedded structs.
- Runtime correctness shows up through hash export/import, HMAC precomputation, and final digest byte swapping all using these buffers consistently.
