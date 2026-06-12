# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.h

## Purpose
This header defines the VF crypto-layer constants, enums, and per-session/per-request context structures used by the algorithm implementation in `otx2_cptvf_algs.c`. It describes how cipher, MAC, and request metadata are stored before they are translated into CPT request-manager objects.

## Important APIs/data structures
- Request classification enums:
  - `enum otx2_cpt_request_type`
  - `enum otx2_cpt_major_opcodes`
  - `enum otx2_cpt_cipher_type`
  - `enum otx2_cpt_mac_type`
  - `enum otx2_cpt_aes_key_len`
- Context/control words:
  - `union otx2_cpt_encr_ctrl`
  - `union otx2_cpt_fc_hmac_ctx`
  - `struct otx2_cpt_fc_ctx`
  - `union otx2_cpt_offset_ctrl`
- Session/request state:
  - `struct otx2_cpt_enc_ctx`
  - `struct otx2_cpt_aead_ctx`
  - `struct otx2_cpt_req_ctx`
  - `struct otx2_cpt_sdesc`
- Public entry points: `otx2_cpt_crypto_init()` and `otx2_cpt_crypto_exit()`.

## Control flow
This header has no executable flow, but it defines the data layout for the algorithm pipeline:
- session initialization fills `struct otx2_cpt_enc_ctx` or `struct otx2_cpt_aead_ctx`,
- per-request code uses `struct otx2_cpt_req_ctx` to stage control words, flexible-crypto context, and the request-manager payload,
- completion callbacks consume the same staged state to validate and clean up the request.

## Dependencies
- Includes Linux crypto hash/skcipher/aead headers plus `otx2_cpt_common.h` and `cn10k_cpt.h`.
- Embeds `struct otx2_cpt_req_info` from the request-manager layer indirectly through `struct otx2_cpt_req_ctx`.

## Integration points
- `otx2_cptvf_algs.c` is the primary consumer.
- `cn10k_cpt_errata_ctx` fields connect this layer to CN10K-specific hardware context helpers.
- The request-manager layer consumes the `struct otx2_cpt_req_info` embedded in `struct otx2_cpt_req_ctx`.

## Risks
- Control-word bitfields are endian-sensitive and must match the hardware interface exactly.
- `OTX2_CPT_MAX_KEY_SIZE` combines encryption and hash key storage in shared buffers, so caller discipline around lengths matters.
- The request context contains both CPT state and fallback request objects, making reqsize calculations and alignment critical.

## Test/build signals
- Build signal: mismatches here break `otx2_cptvf_algs.c` immediately.
- Runtime signal: correct crypto behavior for all registered skcipher/AEAD transforms depends on these context layouts matching the hardware and software expectations.
