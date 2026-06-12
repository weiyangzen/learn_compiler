# Research: sources/linux/drivers/crypto/caam/caamalg_desc.h

## Purpose

This header defines the public sizing constants and exported constructor prototypes for CAAM shared descriptors and job descriptors used by the CAAM crypto drivers. It is the contract between the descriptor-emission implementation in `caamalg_desc.c` and consumers such as `caamalg_qi.c`, which need exact descriptor size estimates and function declarations before building per-transform contexts.

## Important APIs And Data Structures

- Descriptor size macros:
  - AEAD families: `DESC_AEAD_BASE`, `DESC_AEAD_ENC_LEN`, `DESC_AEAD_DEC_LEN`, `DESC_AEAD_GIVENC_LEN`
  - QI AEAD variants: `DESC_QI_AEAD_ENC_LEN`, `DESC_QI_AEAD_DEC_LEN`, `DESC_QI_AEAD_GIVENC_LEN`
  - RFC3686 adjustment: `DESC_AEAD_CTR_RFC3686_LEN`
  - Null AEAD: `DESC_AEAD_NULL_BASE`, `DESC_AEAD_NULL_ENC_LEN`, `DESC_AEAD_NULL_DEC_LEN`
  - GCM and QI GCM: `DESC_GCM_*`, `DESC_QI_GCM_*`
  - RFC4106 and RFC4543 variants including QI-specific lengths
  - Generic skcipher lengths: `DESC_SKCIPHER_BASE`, `DESC_SKCIPHER_ENC_LEN`, `DESC_SKCIPHER_DEC_LEN`
- Blob support constant:
  - `KEYMOD` is the key modifier string `"SECURE_KEY"` used for CAAM protected blob operations.
- Exported APIs:
  - All externally visible constructor entry points implemented in `caamalg_desc.c`, covering AEAD, GCM, RFC4106, RFC4543, ChaCha20-Poly1305, skcipher, XTS, protected blob decapsulation, and direct skcipher job descriptors.

The header itself does not declare new structs, but its prototypes establish dependence on `struct alginfo`, `dma_addr_t`, `u32`, and `bool`.

## Control Flow

This file has no executable control flow. Its operational role is indirect:

1. Callers include the header.
2. Callers use the descriptor length macros to estimate worst-case descriptor footprint.
3. Callers decide whether key material can be inlined into hardware descriptor buffers or must be referenced by DMA pointer.
4. Callers invoke the declared constructor functions to materialize the chosen descriptor form.

The `DESC_QI_*` constants are especially important in the QI backend because that path has to fit job descriptor, shared descriptor, and inline key material into CAAM’s fixed-size descriptor buffer.

## Dependencies

- The header assumes prior visibility of CAAM and kernel scalar types and macros:
  - `u32`
  - `dma_addr_t`
  - `bool`
  - `CAAM_CMD_SZ`
  - `struct alginfo`
- It is paired directly with `caamalg_desc.c`, which must remain consistent with every length macro and every function prototype here.

## Integration Points

- `caamalg_qi.c` includes this header and uses:
  - descriptor length macros inside `desc_inline_query()` and remaining-buffer calculations,
  - constructor prototypes to build per-session encryption and decryption descriptors.
- Other CAAM driver code can include the same header to reuse the exported descriptor builders without duplicating CAAM opcode logic.
- The `KEYMOD` constant integrates with protected-blob handling implemented by `cnstr_desc_protected_blob_decap()`.

## Risks

- The main risk is contract drift: if `caamalg_desc.c` changes the number of emitted CAAM instructions but the corresponding `DESC_*` macro is not updated, callers may incorrectly decide to inline key material and overflow descriptor-buffer assumptions.
- Because the header only carries worst-case length arithmetic, it can conceal mode-specific instruction growth unless maintainers audit both the implementation and these constants together.
- Prototype drift is also risky. If `struct alginfo` usage or parameter ordering changes in the implementation without synchronized header updates, callers may compile incorrectly or fail at build time.

## Test/Build Signals

- Build success requires that all types used in the prototypes are visible at include sites and that callers match the declared signatures.
- Runtime signals are indirect:
  - `desc_inline_query()` decisions in callers should not overrun CAAM descriptor limits.
  - Shared-descriptor creation and subsequent crypto operations should succeed without CAAM status errors.
- Any change to this header should be validated by rebuilding CAAM users and exercising runtime paths that rely on inline-key sizing decisions, especially AEAD/GCM/RFC modes on the QI backend.
