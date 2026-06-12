# Research: sources/linux/drivers/crypto/bcm/spum.h

## Purpose
`spum.h` defines the SPU-M-specific on-wire message structures and bitfields used by `spu.c`. It is the concrete hardware-format companion to the generic interface in `spu.h`.

## Important APIs/data structures
- Size and framing constants such as `SPU_TX_STATUS_LEN`, `SPU_REQ_FIXED_LEN`, `SPU_HEADER_ALLOC_LEN`, `SPU_RESP_HDR_LEN`, `SPU_HASH_RESP_HDR_LEN`, `SPUM_NS2_MAX_PAYLOAD`, and `SPUM_NSP_MAX_PAYLOAD`.
- Error/status bit definitions: `SPU_STATUS_MASK`, `SPU_STATUS_SUCCESS`, `SPU_STATUS_INVALID_ICV`, and `SPU_STATUS_ERROR_FLAG`.
- Wire-format structures:
  - `struct BDESC_HEADER`
  - `struct BD_HEADER`
  - `struct MHEADER`
  - `struct SCTX`
  - `struct SPUHEADER`
- SCTX field masks define how `spu.c` encodes cipher, hash, IV, and BD suppression behavior, including `CIPHER_INBOUND`, `CIPHER_ORDER`, `HASH_ALG`, `HASH_MODE`, `ICV_SIZE`, `CHECK_ICV`, `INSERT_ICV`, and `SCTX_IV`.

## Control flow
As a header, `spum.h` does not implement algorithms, but it dictates the serialization path in `spu.c`. `spum_create_request()` fills `struct SPUHEADER`, then appends any variable-length key/IV payload, then emits `struct BDESC_HEADER` and `struct BD_HEADER`. `spum_dump_msg_hdr()` in turn interprets those same structures and masks to produce a readable debug trace. Response handling also depends on this header’s definition of status field length and error bits.

## Dependencies
- Requires kernel types like `__be16`, `__be32`, and `BIT()`.
- Depends on generic limits such as `MAX_KEY_SIZE` and `MAX_IV_SIZE` being visible to the implementation.

## Integration points
- Directly included by `spu.c`.
- Its payload and response constants are surfaced upward through the `spum_*` helper functions declared in `spu.h`.
- Closely coupled to Broadcom transport code that must place XTS tweaks, STATUS fields, and payload regions exactly where these headers describe.

## Risks
- Every structure is defined in hardware byte order, so misuse without endian conversion is a latent bug source.
- `SPU_HEADER_ALLOC_LEN` is intentionally sized to cover both SPU-M and SPU2 header needs; if max key or IV assumptions change, stale allocation sizing could under-provision buffers.
- NS2 and NSP payload limits are documented differently, so callers must choose the correct helper rather than using constants directly.

## Test/build signals
- The header’s practical validation comes from successful request construction and header dumps in `spu.c`.
- Because the structures map directly onto DMA-visible messages, runtime interoperability testing is much more meaningful than compile-time coverage.
