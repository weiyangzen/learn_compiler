# Research: sources/linux/drivers/crypto/ccree/cc_hw_queue_defs.h

## Purpose
This header defines the CryptoCell hardware-descriptor format and the inline builder API used across the driver to populate descriptor queue entries. It is the core abstraction layer between high-level crypto flows and the six-word command format consumed by the device.

## Important APIs/Data Structures
- `struct cc_hw_desc`: six-word descriptor container with `word[]` and `hword[]` views.
- Enumerations that encode descriptor semantics:
  - `enum cc_dma_mode`
  - `enum cc_flow_mode`
  - `enum cc_setup_op`
  - `enum cc_hash_conf_pad`
  - `enum cc_hw_crypto_key`
  - `enum cc_hw_aes_key_size`
  - `enum cc_hash_cipher_pad`
- Field-mask macros derived from `cc_kernel_regs.h`, such as `WORD1_DIN_SIZE`, `WORD3_DOUT_LAST_IND`, `WORD4_CIPHER_MODE`, and `WORD4_SETUP_OPERATION`.
- Inline descriptor builders:
  - input/output setters: `set_din_type`, `set_din_sram`, `set_din_const`, `set_dout_dlli`, `set_dout_mlli`, `set_dout_sram`, `set_dout_no_dma`
  - flow/setup setters: `set_flow_mode`, `set_setup_mode`, `set_queue_last_ind_bit`
  - crypto configuration: `set_cipher_mode`, `set_hash_cipher_mode`, `set_cipher_config0`, `set_cipher_config1`, `set_cipher_do`, `set_key_size_aes`, `set_hw_crypto_key`
  - special helpers: `set_cpp_crypto_key`, `set_xor_val`, `set_xor_active`, `set_aes_xor_crypto_key`, `set_bytes_swap`, `set_cmac_size0_mode`

## Control Flow
- There is no top-level runtime path here; execution is entirely inline and caller-driven.
- Higher-level code initializes a descriptor with `hw_desc_init`, fills input/output addresses and sizes, marks the flow/setup mode, and optionally marks the queue end.
- `cc_hash.c` uses these helpers to script hash/HMAC/XCBC/CMAC hardware programs.
- `cc_request_mgr.c` uses the same API to build the dummy completion descriptor and to mark initialization sequences as queue-terminating.
- `cc_sram_mgr.c` uses the constant-input and SRAM-output setters to emit descriptor sequences that seed SRAM with digest constants.

## Dependencies
- Includes `cc_kernel_regs.h` for queue word bit definitions and `<linux/bitfield.h>` for `FIELD_PREP`.
- Depends on kernel integer types and, for 64-bit DMA builds, conditional high-address packing into descriptor word 5.

## Integration Points
- This is a shared internal API for essentially every hardware-submitting ccree source file.
- The correctness of request-manager queue submission and hash-program construction is directly determined by these inlines.
- CPP key-slot operations and SM3 selection also route through this header’s helper set.

## Risks
- Because nearly all helpers write raw bitfields, silent semantic breakage is easy: wrong field packing still compiles.
- `set_hash_cipher_mode` hides SM3’s special-case `AES_XOR_CRYPTO_KEY` bit. Callers that bypass it and use `set_cipher_mode` directly for SM3 can program the wrong engine.
- `set_key_size_aes` encodes byte counts into the hardware’s compressed size field; invalid caller sizes produce malformed descriptors.
- Endianness and padding helpers are centralized here, so changing them affects all algorithms.

## Test/Build Signals
- Build signal is mostly indirect through all ccree objects that use these inlines.
- Runtime signal comes from any descriptor-driven operation: hashing, MACs, SRAM initialization, and request completion all fail visibly if packing is wrong.
- Good coverage includes both DLLI and MLLI paths, 64-bit DMA platforms, and SM3/XCBC/CMAC special flows that use less common helper combinations.
