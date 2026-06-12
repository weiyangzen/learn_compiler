# Research: sources/linux/drivers/crypto/bcm/spu.h

## Purpose
`spu.h` is the hardware-neutral contract for Broadcom SPU backends. It defines common enums, request parameter structures, sizing constants, and function prototypes used by both the SPU-M implementation in `spu.c` and the SPU2 implementation in `spu2.c`.

## Important APIs/data structures
- Enums normalize algorithm choices across hardware generations: `enum spu_cipher_alg`, `enum spu_cipher_mode`, `enum spu_cipher_type`, `enum hash_alg`, `enum hash_mode`, `enum hash_type`, and `enum aead_type`.
- `struct spu_request_opts` captures per-request policy such as inbound/outbound, auth ordering, AEAD mode, ESP mode, BD suppression, and RFC4543 handling.
- `struct spu_cipher_parms`, `struct spu_hash_parms`, and `struct spu_aead_parms` carry the material each backend needs to build wire-format headers.
- Inline helpers:
  - `spu_req_incl_icv()` tells callers whether GCM/CCM decrypt requests must carry the ICV separately.
  - `spu_real_db_size()` computes the total data-buffer size the SPU should see after AAD, IV, prebuffers, payload, and pads are concatenated.
- Prototypes define the backend surface for SPU-M (`spum_*`) and reference common rules and constants like `SPU_PAD_LEN_MAX`, `SPU_GCM_CCM_ALIGN`, `SPU_SUPDT_LEN`, `SPU_INVALID_ICV`, and `SPU_MAX_PAYLOAD_INF`.

## Control flow
This header does not execute logic beyond the two inline helpers, but it defines the calling convention that structures the Broadcom driver stack. Higher layers fill the request parameter structs, choose a backend based on hardware generation, call the corresponding `spum_*` or `spu2_*` functions to size headers and pads, and then use the same structs again for IV updates, response parsing, and status handling.

The inline `spu_req_incl_icv()` affects control flow in callers by steering whether the authentication tag is sent as a detached input buffer during AEAD decrypt. `spu_real_db_size()` similarly centralizes the payload-size formula that both backends reuse while formatting descriptors.

## Dependencies
- Includes `<linux/types.h>` and `<linux/scatterlist.h>` for fundamental kernel types.
- Includes `<crypto/sha1.h>` and `<crypto/sha2.h>` because digest sizing helpers and constants rely on SHA family definitions.
- Uses `MAX_HASH_BLOCK_SIZE`, `MAX_KEY_SIZE`, `MAX_IV_SIZE`, and CCM constants expected from adjacent Broadcom crypto headers included by implementation files.

## Integration points
- Shared by `spu.c`, `spu2.c`, and `util.c`.
- Lets upper Broadcom crypto code remain independent of the specific SPU wire format by exposing unified enums and parameter containers.
- Acts as the bridge between descriptor-construction code and debug/reporting code through the exported name arrays and function prototypes.

## Risks
- Some enum values intentionally alias each other to model different interpretations on different hardware generations, for example `CIPHER_MODE_ECB` and `CIPHER_MODE_NONE`, or `HASH_MODE_NONE` and `HASH_MODE_XCBC`. That is convenient for backends but can be confusing and easy to misuse in generic code.
- The request structs assume callers understand nuanced field semantics such as `iv_len` including salt, `pad_len` being signed for rollover handling, and `ret_iv_off` being an offset into a full IV.
- The file exposes separate `spum_*` and `spu2_*` interfaces rather than a single ops table, so backend selection remains a responsibility of surrounding code.

## Test/build signals
- As a header, its main build signal is that both SPU backends and utility code compile against a consistent interface.
- Inline helpers encode policy directly in headers, so changes here immediately affect all compilation units without linker-level visibility.
- The presence of exhaustive function prototypes and shared constants suggests it is the canonical interface boundary for Broadcom SPU research and regression review.
