# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-io.h

## Purpose
`iwl-io.h` declares the common iwlwifi register I/O API and provides inline bit/periphery helpers. It separates callers from transport-specific PCIe access while preserving explicit locked versus no-grab periphery operations.

## Important APIs/Data Structures
- Declares basic MMIO accessors, polling helpers, direct register helpers, PRPH helpers, `iwl_force_nmi()`, `iwl_trans_activate_nic()`, and `iwl_dump_fh()`.
- Inline `iwl_set_bit()` and `iwl_clear_bit()` delegate to `iwl_trans_set_bits_mask()`.
- Inline UMAC helpers translate logical UMAC periphery offsets through `trans->mac_cfg->umac_prph_offset`.

## Control Flow
Most behavior is implemented in `iwl-io.c`. Inline helpers either set/clear masks directly or add the generation-specific UMAC offset before calling normal PRPH accessors. The `iwl_write_prph()` convenience wrapper calls `iwl_write_prph_delay()` with zero delay.

## Dependencies
The header includes `iwl-devtrace.h` indirectly for traced I/O declarations and `iwl-trans.h` for `struct iwl_trans`, transport register operations, and MAC configuration.

## Integration Points
Callers in transport, scheduler, NVM, reset, and debug paths include this file to avoid directly using PCIe-specific routines. The UMAC offset helpers are important for code that must address the same logical register across AX200-era address-space changes.

## Risks
The API exposes both locked and no-grab PRPH variants. Misusing no-grab functions outside an access-protected region can race with device power state. The UMAC helpers assume `umac_prph_offset` is correctly initialized for the current family; a bad configuration redirects all UMAC accesses.

## Test/Build Signals
Build validates declarations against `iwl-io.c` and transport symbols. Runtime signals include successful register polling, absence of NIC-access warnings, and correct behavior across device families that differ in UMAC PRPH base.
