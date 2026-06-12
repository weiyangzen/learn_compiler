# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xccvf/adf_dh895xccvf_hw_data.h

## Purpose
This header declares the DH895xCC VF hardware-data init/cleanup functions and defines the fixed BAR, ring, accelerator, and engine constants for the virtual function.

## Important APIs / Data Structures
- Constants for BAR IDs and queue layout such as `ADF_DH895XCCIOV_PMISC_BAR`, `ADF_DH895XCCIOV_ETR_BAR`, `ADF_DH895XCCIOV_RX_RINGS_OFFSET`, and `ADF_DH895XCCIOV_TX_RINGS_MASK`.
- Fixed topology constants like one accelerator, one engine, and one bank.
- Prototypes for `adf_init_hw_data_dh895xcciov()` and `adf_clean_hw_data_dh895xcciov()`.

## Control Flow
Header-only metadata consumed by VF probe and hardware-data setup paths.

## Dependencies
- No external structures beyond the forward-declared QAT hardware-data type used by the function prototypes.

## Integration Points
- Shared between the VF PCI driver and the VF hardware-data implementation.

## Risks
- Incorrect fixed constants would immediately distort VF ring layout or BAR mapping.

## Test / Build Signals
- Compile-time integration only; runtime validation comes from successful VF probe and queue initialization.
