# Research: sources/linux/drivers/crypto/intel/iaa/iaa_crypto_comp_fixed.c

## Purpose
This file registers and initializes the IAA driver’s fixed-Huffman compression mode. It packages the RFC 1951 fixed literal/length and distance tables into the format expected by IAA hardware and exposes module-level init/cleanup helpers used by the main driver.

## Important APIs/data structures
- `fixed_ll_sym[286]` and `fixed_d_sym[30]` are the precomputed Huffman tables for fixed deflate mode.
- `init_fixed_mode()` initializes the per-device `struct aecs_comp_table_record` by setting CRC/checksum state and seeding the output accumulator with the fixed-header bits.
- `iaa_aecs_init_fixed()` calls `add_iaa_compression_mode()` with:
  - name `"fixed"`
  - the fixed Huffman tables
  - `init_fixed_mode` as the per-device initializer
  - no custom free callback
- `iaa_aecs_cleanup_fixed()` removes the mode via `remove_iaa_compression_mode("fixed")`.

## Control flow
- Module initialization in the main driver calls `iaa_aecs_init_fixed()`.
- That function registers the mode in the global compression-mode table managed by `iaa_crypto_main.c`.
- When each IAA device is later initialized, the core driver allocates a per-device AECS buffer, copies the fixed tables into it, and calls `init_fixed_mode()` to finalize device-local state.
- Module cleanup eventually calls `iaa_aecs_cleanup_fixed()` to unregister the mode after devices are gone.

## Dependencies
- Internal IDXD definitions from `"idxd.h"`.
- Shared mode/AECS declarations and registration APIs from `"iaa_crypto.h"`.
- The mode-registration logic implemented in `iaa_crypto_main.c`.

## Integration points
- Supplies the only compression mode visible in the listed source set: `IAA_MODE_FIXED`.
- Its registration function is called directly from `iaa_crypto_init_module()` in `iaa_crypto_main.c`.
- Its per-device initialization callback fills the AECS tables later consumed by compression and verification descriptors.

## Risks
- The fixed Huffman tables are pure data, so the main risk is table correctness; any mismatch against RFC 1951 or hardware bit ordering would break all fixed-mode compression.
- `init_fixed_mode()` assumes the AECS accumulator state and header-bit placement required by hardware; that contract is hardware-specific and fragile if the descriptor format changes.

## Test/build signals
- Successful `add_iaa_compression_mode("fixed", ...)` registration is the primary initialization signal.
- The debug log in `iaa_aecs_init_fixed()` indicates successful fixed-mode setup.
- There are no dedicated tests in this file; correctness is indirectly exercised when the main driver compresses with `IAA_MODE_FIXED`.
