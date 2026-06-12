# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_common.h

## Purpose

`chcr_common.h` provides shared Chelsio crypto helper definitions for the KTLS offload implementation. It defines AES-GCM/TLS hardware constants, the KTLS key-context layout, key-context bitfield helpers, and small inline queue/descriptor utilities used when constructing Chelsio TX work requests.

## Important APIs and Data Structures

- Constants define salt size, key sizes, cipher/auth modes, CPL length encoding, sequence-number control, protocol versions, and AES block length.
- `struct ktls_key_ctx` stores a Chelsio key-context header, salt, IV/auth value, and key/tag-sized key material for TLS AES-GCM offload.
- Bitfield macros such as `KEY_CONTEXT_CTX_LEN_V()`, `KEY_CONTEXT_SALT_PRESENT_F`, `KEY_CONTEXT_VALID_F`, `KEY_CONTEXT_CK_SIZE_V()`, and `KEY_CONTEXT_MK_SIZE_V()` build the hardware key-context header.
- `FILL_KEY_CTX_HDR()` combines key-context flags and sizes into the big-endian header used by descriptors.
- `chcr_copy_to_txd()` copies arbitrary data into a TX descriptor ring while handling wraparound at `q->stat` and zero-padding to alignment.
- Queue helpers `chcr_txq_avail()`, `chcr_txq_advance()`, `chcr_eth_txq_stop()`, `chcr_sgl_len()`, and `chcr_flits_to_desc()` mirror common Chelsio TX queue operations.

## Control Flow

The header supplies inline building blocks. A KTLS transmit path can compute descriptor demand with `chcr_sgl_len()` and `chcr_flits_to_desc()`, check credits with `chcr_txq_avail()`, stop the queue with `chcr_eth_txq_stop()` when credits are low, copy key/context or packet metadata into the ring using `chcr_copy_to_txd()`, and finally advance producer state with `chcr_txq_advance()`. Key setup code uses `FILL_KEY_CTX_HDR()` and `struct ktls_key_ctx` to encode hardware crypto context.

## Dependencies

The header includes `cxgb4.h` for Chelsio queue structures such as `struct sge_txq` and `struct sge_eth_txq`, plus queue constants like `SGE_MAX_WR_LEN`. It expects TLS cipher constants such as `TLS_CIPHER_AES_GCM_128_KEY_SIZE` and `TLS_CIPHER_AES_GCM_256_TAG_SIZE` to be available through included kernel/cxgb4 headers in the compilation unit. It uses Linux helpers including `memcpy()`, `PTR_ALIGN()`, `likely()`, `WARN_ON()`, and endian conversion.

## Integration Points

- Included by the Chelsio KTLS implementation (`chcr_ktls.c`) to share descriptor and key-context helpers.
- Integrates KTLS crypto metadata with Chelsio hardware key-context format.
- Reuses base cxgb4 TX queue structures and netdev queue stop mechanics.
- Encodes hardware values consumed by Chelsio CPL/ULPTX work requests.

## Risks

- `chcr_copy_to_txd()` performs pointer arithmetic over a ring descriptor area; incorrect length or position inputs can overwrite descriptor status space or mis-handle wraparound.
- Key-context macro values must match hardware definitions; wrong bit shifts or missing flags would cause hardware crypto failures.
- `struct ktls_key_ctx.key` is sized around current AES-GCM TLS assumptions; additional cipher suites would need structure and macro review.
- Queue helpers do not perform locking; callers must already be in the correct TX serialization context.

## Test and Build Signals

Build signals include successful KTLS module compilation with no missing TLS constants or cxgb4 queue fields. Runtime signals include correct TLS offload key programming, valid descriptor wraparound behavior under ring-boundary tests, proper queue stop/advance accounting, and successful AES-GCM TLS traffic over Chelsio T6 hardware.
