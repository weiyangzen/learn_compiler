# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_i225.h

## Purpose
`igc_i225.h` declares the i225-specific support functions implemented in `igc_i225.c`. It is the public header for device-specific SW/FW synchronization, NVM setup, flash detection, EEE, and LTR behavior.

## Important APIs/Data Structures
The declared APIs are `igc_acquire_swfw_sync_i225()`, `igc_release_swfw_sync_i225()`, `igc_init_nvm_params_i225()`, `igc_get_flash_presence_i225()`, `igc_set_eee_i225()`, and `igc_set_ltr_i225()`. No data structures are defined here.

## Control Flow
There is no executable control flow. The declarations enable common code and operation-table initialization to call into i225-specific implementations.

## Dependencies
The header assumes `struct igc_hw`, `s32`, `u16`, and `bool` are visible through including headers. It has an include guard but no direct Linux type include, relying on the surrounding igc include order.

## Integration Points
`igc_hw.h` includes this header, making the i225 declarations available throughout the hardware abstraction layer. `igc_mac.c` directly calls `igc_set_ltr_i225()`, and ethtool/diagnostic paths indirectly depend on NVM ops initialized by `igc_init_nvm_params_i225()`.

## Risks
The header is small, so the primary risks are signature drift from the implementation and include-order fragility for type definitions. Any change to the EEE or LTR API must be coordinated with callers that currently pass booleans for speed advertisement or link state.

## Test/Build Signals
Compiler errors in callers are the main signal for declaration mismatches. Runtime signals are inherited from the implementation: NVM operation setup, SW/FW sync behavior, EEE configuration, and LTR programming.
