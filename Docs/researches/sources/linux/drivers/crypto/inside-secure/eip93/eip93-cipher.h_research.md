# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-cipher.h

## Purpose
- Defines the shared per-transform and per-request structures used by both EIP93 skcipher and AEAD request paths.
- Publishes the common request-submission and completion helpers implemented outside the algorithm frontend files.

## Important APIs/Data Structures
- `struct eip93_crypto_ctx` is the transform-scoped state: device pointer, algorithm flags, SA record pointer, RFC3686 nonce, block size, mapped SA DMA address, AEAD auth/AAD caching state, and algorithm type.
- `struct eip93_cipher_reqctx` is the request-scoped state: descriptor flags, direction/mode flags, lengths, IV size, SA and state DMA addresses, live scatterlist pointers, SG entry counts, and optional overflow-counter state for CTR mode.
- Declares `check_valid_request()`, `eip93_unmap_dma()`, `eip93_send_req()`, `eip93_handle_result()`, and `eip93_skcipher_handle_result()`, which collectively form the shared request lifecycle.

## Control Flow
- The header itself has no runtime logic, but its structs define the data handoff sequence across `eip93-cipher.c`, `eip93-aead.c`, `eip93-common.c`, and `eip93-main.c`.
- Frontend files populate `eip93_crypto_ctx` during `cra_init` and `setkey`, then fill `eip93_cipher_reqctx` per operation before calling `eip93_send_req()`.
- Completion paths use the same request context to undo DMA mappings and restore IV/hash state before the algorithm-specific completion helper notifies the Crypto API.

## Dependencies
- Includes `eip93-main.h`, so it inherits the core device, ring, and algorithm-flag definitions from the EIP93 platform layer.
- Depends on `struct sa_record`, `struct sa_state`, and `struct eip93_descriptor` from `eip93-regs.h`, though those come indirectly through inclusion order in consumers.

## Integration Points
- Serves as the primary contract between algorithm frontends (`eip93-cipher.c`, `eip93-aead.c`) and the transport layer (`eip93-common.c`).
- Its `desc_flags` field is interpreted by `eip93-main.c` result dispatch to choose between skcipher, AEAD, and hash completion handlers.

## Risks
- The header is structurally dense and depends on several opaque hardware structs being visible through indirect includes, so reordering includes in consumers can break compilation.
- `eip93_crypto_ctx` mixes transform-lifetime fields with per-request DMA state such as `sa_record_base`, which increases the chance of stale mapping or direction-state bugs across requests.

## Test/Build Signals
- The strongest build signal is cross-file type compatibility: all listed EIP93 implementation units depend on these exact field names and semantics.
- Runtime signals are indirect; if these layouts drift, descriptor submission, completion dispatch, or DMA teardown will fail in multiple algorithms at once.
