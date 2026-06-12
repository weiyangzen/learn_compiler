# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_hw.c

## Purpose
`txgbe_hw.c` implements TXGBE hardware reset, secure Tx path gating, thermal sensor initialization, and EEPROM checksum validation.

## important APIs/data structures
Public APIs are `txgbe_disable_sec_tx_path()`, `txgbe_enable_sec_tx_path()`, `txgbe_validate_eeprom_checksum()`, and `txgbe_reset_hw()`. Internal helpers include thermal threshold initialization and EEPROM checksum calculation. State is stored in `struct wx`, especially MAC type, media type, bus function, EEPROM info, permanent MAC, and thermal sensor data.

## control flow
Secure Tx disable sets a control bit and polls for ready; enable clears it and flushes writes. EEPROM validation reads a first word as a quick availability check, calculates checksum across the NVM image while skipping AML I2C pointer ranges, reads the stored checksum, and compares. Hardware reset stops the adapter, optionally asserts LAN reset for non-copper media, waits for flash load, resets misc/thermal state, enables AML-specific BME/RSC settings, clears counters, reloads permanent MAC, initializes receive addresses, and restores PCI bus mastering.

## Dependencies
Dependencies include Linux ethernet, string, iopoll, types, PCI APIs, shared `wx_type.h` and `wx_hw.h`, plus local `txgbe_type.h` and `txgbe_hw.h`.

## integration points
`txgbe_main.c` calls `txgbe_reset_hw()` during probe, reset, and up/down paths; probe uses `txgbe_validate_eeprom_checksum()`. FDIR configuration and AML link-up paths use secure path enable/disable helpers.

## Risks
EEPROM checksum logic depends on correct NVM offsets and AML skip ranges. Reset behavior differs by media and MAC type; missed flash-load or reset timing causes probe failure. Thermal setup only applies to SP physical port 0.

## test/build signals
Runtime signals include successful EEPROM checksum validation, reset completion, permanent MAC loading, thermal alarm register programming on supported SP port 0, and FDIR/AML paths successfully toggling secure Tx. Build signal is inclusion in `txgbe-objs`.
