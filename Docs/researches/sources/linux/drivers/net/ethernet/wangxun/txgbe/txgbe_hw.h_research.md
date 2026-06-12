# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_hw.h

## Purpose
`txgbe_hw.h` declares TXGBE hardware helper functions for secure Tx path control, EEPROM checksum validation, and hardware reset.

## important APIs/data structures
Declared functions are `txgbe_disable_sec_tx_path()`, `txgbe_enable_sec_tx_path()`, `txgbe_validate_eeprom_checksum()`, and `txgbe_reset_hw()`, all operating on `struct wx`.

## control flow
The header has no runtime logic. It supports probe/reset paths and FDIR/link paths that need to gate hardware data paths.

## Dependencies
Consumers require `struct wx`. Implementations rely on shared and TXGBE register definitions.

## integration points
`txgbe_main.c`, `txgbe_aml.c`, and `txgbe_fdir.c` include or use these declarations for reset and data-path control.

## Risks
Prototype changes affect central TXGBE lifecycle paths. The secure Tx helpers are low-level sequencing primitives and should be used only where hardware state is expected to tolerate path gating.

## test/build signals
Successful TXGBE compilation validates the header. Runtime validation includes probe/reset success and FDIR/AML link setup without path-gating failures.
