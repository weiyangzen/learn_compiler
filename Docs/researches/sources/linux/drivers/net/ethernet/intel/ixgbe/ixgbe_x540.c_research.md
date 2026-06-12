# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_x540.c

## Purpose

This file implements X540-generation ixgbe hardware behavior and publishes the `ixgbe_X540_info` descriptor used by probe-time setup. It supplies X540-specific invariants, reset/start sequencing, copper link setup delegation, EEPROM/flash checksum handling, software/firmware semaphore handling, LED blinking behavior, and operation-table wiring to generic ixgbe helpers.

## Important APIs/Data Structures

- Public X540 entry points include `ixgbe_get_media_type_X540`, `ixgbe_get_invariants_X540`, `ixgbe_setup_mac_link_X540`, `ixgbe_reset_hw_X540`, `ixgbe_start_hw_X540`, `ixgbe_init_eeprom_params_X540`, `ixgbe_acquire_swfw_sync_X540`, `ixgbe_release_swfw_sync_X540`, `ixgbe_init_swfw_sync_X540`, `ixgbe_blink_led_start_X540`, and `ixgbe_blink_led_stop_X540`.
- Static EEPROM helpers wrap generic EERD/EEWR access under the X540 software/firmware semaphore: `ixgbe_read_eerd_X540`, `ixgbe_read_eerd_buffer_X540`, `ixgbe_write_eewr_X540`, and `ixgbe_write_eewr_buffer_X540`.
- Static flash/checksum helpers include `ixgbe_calc_eeprom_checksum_X540`, `ixgbe_validate_eeprom_checksum_X540`, `ixgbe_update_eeprom_checksum_X540`, `ixgbe_update_flash_X540`, and `ixgbe_poll_flash_update_done_X540`.
- Semaphore internals are split between public resource locks and low-level hardware lock helpers: `ixgbe_get_swfw_sync_semaphore` and `ixgbe_release_swfw_sync_semaphore`.
- Operation tables `mac_ops_X540`, `eeprom_ops_X540`, and `phy_ops_X540` map X540 behavior to a mix of local functions and generic helpers; `ixgbe_mvals_X540` provides register-value mappings; `ixgbe_X540_info` ties all of these together with generic mailbox ops.

## Control Flow

Initialization starts with `ixgbe_get_invariants_X540`, which records X540 queue counts, RAR count, multicast/VLAN filter table sizes, receive packet-buffer size, MSI-X vector count, and the copper PHY power hook. `ixgbe_X540_info` then exposes these invariants plus operation tables for the rest of the driver.

Reset flow in `ixgbe_reset_hw_X540` stops the adapter, clears pending Tx work, acquires the PHY semaphore mask, writes `IXGBE_CTRL_RST`, releases the semaphore, polls for reset completion, handles the double-reset flag if set, programs receive packet-buffer size, restores the permanent MAC address, reinitializes receive address registers, and, for non-E610 use, restores SAN MAC and WWN prefix state.

EEPROM flow initializes flash-backed NVM sizing from `IXGBE_EEC(hw)`, serializes reads/writes with `IXGBE_GSSR_EEP_SM`, calculates checksum by reading base EEPROM words and selected pointed sections without nested locks, validates against `IXGBE_EEPROM_CHECKSUM`, writes an updated checksum with EEWR, then triggers flash update by setting `IXGBE_EEC_FLUP` and polling `IXGBE_EEC_FLUDONE`.

Semaphore flow first acquires low-level SMBI/REGSMP protection, then checks `IXGBE_SWFW_SYNC(hw)` software, firmware, hardware, and I2C masks. It waits for resources, has fallback behavior when firmware/hardware appear stuck, and releases requested software bits through `ixgbe_release_swfw_sync_X540`. `ixgbe_init_swfw_sync_X540` force-cleans potentially stale semaphores during recovery.

LED blink flow validates the LED index, forces link in `IXGBE_MACC` when needed so hardware blinking works, sets LED blink bits in `IXGBE_LEDCTL`, and later restores link-active LED mode while clearing forced MAC link bits.

## Dependencies

- Linux kernel headers: `<linux/pci.h>`, `<linux/delay.h>`, and `<linux/sched.h>`.
- ixgbe local headers: `ixgbe.h`, `ixgbe_mbx.h`, `ixgbe_phy.h`, and `ixgbe_x540.h`.
- Generic ixgbe helpers for adapter stop/start, queue cleanup, MAC address programming, receive address initialization, flow control, mailbox ops, PHY setup, I2C access, PBA reads, anti-spoofing, Rx buffer toggles, AUTOC protection, and copper PHY power control.
- Register and bit definitions from `ixgbe_type.h`, especially EEC, CTRL, SWFW sync, SWSM, LEDCTL, MACC, RXPBSIZE, GSSR, and EEPROM checksum constants.

## Integration Points

- Probe code selects `ixgbe_X540_info` for X540 devices and copies its operation tables into `struct ixgbe_hw`.
- Common ixgbe reset, open, close, ethtool, link, NVM, and LED paths call through the operation pointers populated here.
- EEPROM and flash operations integrate with any path that reads PBA data, validates NVM, writes NVM words, or requests checksum updates.
- PHY integration is mostly generic copper PHY behavior, but X540 guarantees copper media and provides the X540 semaphore and power-control context expected by generic PHY helpers.
- E610 reuse is explicitly acknowledged in reset: SAN MAC and WWN handling is skipped when `hw->mac.type == ixgbe_mac_e610`, showing that this code path may be shared beyond pure X540 behavior.

## Risks

- Reset sequencing is timing-sensitive and uses sleeps, polling, and a possible double-reset loop. Incorrect ordering can leave Tx pending, semaphores held, or receive address state inconsistent.
- EEPROM checksum and flash update code deliberately bypasses operation-table reads/writes inside locked regions to avoid nested semaphore acquisition. Replacing those generic calls with table calls would risk deadlock.
- Semaphore fallback behavior can force ownership when firmware or other software appears stuck. That is necessary recovery logic but dangerous if timeout assumptions are wrong.
- `ixgbe_update_flash_X540` has revision-specific behavior for revision ID 0 and secondary sector validity, so flash update testing must include affected hardware revisions if possible.
- LED blinking forces MAC link when physical link is down and relies on the stop path to undo it; interrupted or partial flows could leave forced link bits set.

## Test/Build Signals

- Compile signal: `ixgbe_X540_info` must satisfy `struct ixgbe_info` and all operation table function signatures from `ixgbe_type.h`.
- Hardware smoke tests should cover probe, reset, adapter start, link setup on copper media, Tx/Rx traffic, interrupt/vector sizing, and unload/reload after reset.
- NVM tests should cover EEPROM parameter initialization, single and buffer EERD/EEWR access, checksum validation, checksum update, and flash update timeout handling.
- Concurrency/recovery signals include semaphore acquisition under simultaneous NVM/PHY/I2C access, init-time semaphore cleanup, and behavior when firmware holds a resource longer than expected.
- LED tests should cover valid indices 0-3, invalid index rejection with `-EINVAL`, blinking with link up, blinking with link down, and stop restoring `IXGBE_MACC` forced-link bits.
