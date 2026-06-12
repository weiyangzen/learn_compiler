# Research: sources/linux/drivers/crypto/sa2ul.h

## Purpose
This header defines the hardware contract and driver-private data model for the TI K3 SA2UL crypto accelerator. It supplies register offsets, engine IDs, command-label layout constants, security-context sizing rules, request subtype encodings, algorithm enums, and the core structures shared across the implementation.

## Important APIs and Data Structures
- Register and enable constants: `SA_ENGINE_STATUS`, `SA_ENGINE_ENABLE_CONTROL`, and `SA_EEC_*` bits describe how the probe code enables encryption, authentication, TRNG, context cache, and CPPI ports.
- Request tagging constants: `SA_REQ_SUBTYPE_ENC`, `SA_REQ_SUBTYPE_DEC`, `SA_REQ_SUBTYPE_SHIFT`, `SA_REQ_SUBTYPE_MASK` encode encrypt/decrypt subtype into request type words returned by hardware.
- Security-context sizing helpers: `SA_CTX_SIZE_TO_DMA_SIZE()`, `SA_CTX_ENC_TYPE*`, `SA_CTX_AUTH_TYPE*`, `SA_CTX_MAX_SZ`, and `SA_CTX_DMA_SIZE_*`.
- Command-label layout: `SA_CMDL_OFFSET_*`, `SA_CMDL_HEADER_SIZE_BYTES`, `SA_CMDL_MAX_SIZE_BYTES`, `SA_MAX_CMDL_WORDS`, and `struct sa_cmdl_param_info`.
- `struct sa_cmdl_upd_info`: tracks which command-label fields need runtime patching and where they live.
- `struct sa_ctx_info`: DMA-backed security context plus command-label template and EPIB words.
- `struct sa_tfm_ctx`: per-transform master state shared by skcipher/ahash/aead setup and fallback logic.
- `struct sa_sha_req_ctx`: hash request extension containing a full command-label buffer and fallback request.
- `struct sa_crypto_data`: device-wide MMIO/DMA/security-context allocator state.
- Enumerations `sa_submode`, `sa_ealg_id`, `sa_aalg_id`, and `sa_eng_algo_id` define the algorithm namespace used by the implementation.

## Control Flow
The header does not execute logic, but it shapes the control flow in `sa2ul.c`. Probe uses `SA_EEC_*` bits and `struct sa_crypto_data` to enable the engine and track DMA channels. TFM setup uses `struct sa_tfm_ctx` and `struct sa_ctx_info` to allocate per-direction security contexts. Request submission uses `struct sa_cmdl_upd_info` and the `SA_CMDL_OFFSET_*` layout to patch command labels with IVs, payload lengths, and authentication metadata before DMA submission. Completion uses request subtype bits to disambiguate operation types.

## Dependencies
- Linux crypto headers for AES and SHA block/digest sizing.
- Kernel bitops and DMA-related macros used indirectly through fields like `ctx_bm`.
- The implementation file `sa2ul.c`, which consumes nearly every constant and structure in this header.

## Integration Points
- Serves as the shared ABI between the SA2UL implementation and any future split implementation files for other SA features.
- Encodes SoC-independent hardware concepts such as engine IDs (`SA_ENG_ID_EM1`, `SA_ENG_ID_AM1`, `SA_ENG_ID_OUTPORT2`) and command-label capacity (`SA_DMA_NUM_PS_WORDS` / `SA_DMA_NUM_EPIB_WORDS`).
- Makes explicit that the driver supports multiple crypto families through one common transform context and one security-context layout.

## Risks
- The header duplicates several offset macros (`SA_CTX_ENC_KEY_OFFSET` and related AUX offsets appear twice). That is harmless if values stay identical, but it is a maintenance risk.
- Many constants are layout-sensitive magic numbers. If the hardware programming model changes, stale header definitions would silently misprogram command labels or security contexts.
- `SA_MAX_NUM_CTX` is fixed at 512 and `SA_MAX_DATA_SZ` is fixed to `U16_MAX`; these limits directly shape runtime fallback behavior and scalability.
- Comments note that packet sizes 240..255 can yield unpredictable results; that hazard is defined here and must be consistently respected by all callers.

## Test and Build Signals
- Build signals: include guard `_K3_SA2UL_` and the concentration of shared structs indicate this header is the private backbone for `sa2ul.c`.
- Structural signals: the presence of fallback members in `struct sa_tfm_ctx` and `struct sa_sha_req_ctx` confirms the implementation is expected to embed software fallback requests directly in request contexts.
- Configuration signals: the header exposes the supported algorithm taxonomy and hardware engine routing needed to verify command-label generation in unit or integration tests.
