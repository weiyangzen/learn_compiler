# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_i225.c

## Purpose
`igc_i225.c` contains i225-family hardware-specific support for SW/FW synchronization, NVM/flash access, EEE configuration, and LTR threshold programming. It provides device-specific operation implementations that are bound into `struct igc_hw`.

## Important APIs/Data Structures
Exported functions are `igc_acquire_swfw_sync_i225()`, `igc_release_swfw_sync_i225()`, `igc_init_nvm_params_i225()`, `igc_get_flash_presence_i225()`, `igc_set_eee_i225()`, and `igc_set_ltr_i225()`.

Static helpers include NVM semaphore wrappers, `igc_get_hw_semaphore_i225()`, burst read/write helpers using `IGC_EERD_EEWR_MAX_COUNT`, checksum validation/update helpers, flash update polling via `IGC_EECD_FLUDONE_I225`, and the low-level Shadow RAM write routine `igc_write_nvm_srwr()`.

## Control Flow
Semaphore acquisition first waits for the software semaphore bit, optionally clears a stuck semaphore once, then tries to latch the firmware semaphore bit. `igc_acquire_swfw_sync_i225()` wraps that hardware semaphore and waits until neither SW nor FW owns the requested resource mask before marking it owned by software.

NVM initialization selects operation pointers based on flash presence. With flash, read/write/checksum/update operations use synchronized Shadow RAM and flash commit paths; without flash, reads use EERD and write/update/validate are left unavailable. EEE programming toggles advertisement and LPI bits based on `hw->dev_spec._base.eee_enable`. LTR programming derives thresholds from link speed, EEE wake timing, and RX packet buffer size, then writes min/max LTR registers only when values change.

## Dependencies
The file includes Linux bitfield and delay headers plus `igc_hw.h`. It uses register accessors, `hw_dbg`, NVM helpers such as `igc_read_nvm_eerd()` and `igc_validate_nvm_checksum()`, device-specific fields in `hw->dev_spec._base`, MAC speed/duplex operations, and constants from `igc_defines.h`.

## Integration Points
`igc_init_nvm_params_i225()` is the binding point for NVM operations later used by ethtool EEPROM access, diagnostics, and hardware setup. SW/FW sync functions are referenced by MAC operation tables. EEE and LTR functions are called from link setup and ethtool EEE flows.

## Risks
Semaphore handling is sensitive: failures must release hardware semaphores without hanging the kernel. Burst read/write loops compute chunk sizes and must avoid holding synchronization too long. NVM writes can leave partially written Shadow RAM on error and require checksum/flash commit afterward. LTR calculations assume valid speed and packet buffer size; incorrect values can misprogram latency tolerance.

## Test/Build Signals
Build signals are successful linkage with NVM helper functions and hardware structures. Runtime signals include successful NVM checksum validation, EEPROM read/write via ethtool, flash update completion, absence of SW/FW sync timeout logs, correct EEE advertisement state, and stable link/LTR behavior across 10/100/1000/2500 Mbps modes.
