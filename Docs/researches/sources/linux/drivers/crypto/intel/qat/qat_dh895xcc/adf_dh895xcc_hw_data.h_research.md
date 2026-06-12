# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.h

## Purpose
This header declares the DH895xCC hardware-data initializer and cleanup functions and defines the constants that describe BAR layout, fuse fields, resource limits, interrupt bit packing, AE-to-function register counts, clock rate, and firmware filenames.

## Important APIs / Data Structures
- BAR and resource constants such as `ADF_DH895XCC_SRAM_BAR`, `ADF_DH895XCC_PMISC_BAR`, `ADF_DH895XCC_ETR_BAR`, and `ADF_DH895XCC_ETR_MAX_BANKS`.
- Fuse and SKU helpers including `ADF_DH895XCC_FUSECTL_SKU_MASK` and accelerator/engine masks.
- VF2PF interrupt packing macros for lower and upper source/mask fields.
- Firmware-name constants `ADF_DH895XCC_FW` and `ADF_DH895XCC_MMP`.
- Function declarations `adf_init_hw_data_dh895xcc()` and `adf_clean_hw_data_dh895xcc()`.

## Control Flow
Header-only definitions used by probe code and hardware-data setup. Callers include it to interpret fuse bits, choose BAR indices, and expose firmware files.

## Dependencies
- `linux/units.h` for `HZ_PER_MHZ`.

## Integration Points
- Shared contract between the DH895xCC PCI driver and its hardware-data implementation.
- Firmware constants feed module metadata and firmware-loader requests.

## Risks
- Incorrect constants would mis-map BARs, miscompute masks, or request the wrong firmware blobs.

## Test / Build Signals
- Compile-time only, but runtime issues surface immediately during probe if these constants drift from hardware reality.
