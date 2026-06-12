# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/fw.c

## Purpose

This file owns MVM firmware bring-up and related platform configuration. It starts INIT/regular/WoWLAN firmware images, waits for alive and calibration notifications, initializes NVM/PHY/paging/RSS/queues/station mappings, applies regulatory and power-limit BIOS tables, handles recovery command exchange, and synchronizes subsystems such as LED, scan, PTP, MEI, TAS/UATS, PPAG, SAR, SGOM, and RFI.

## Important APIs/Data Structures

- Major public entry points are `iwl_run_init_mvm_ucode()`, `iwl_mvm_up()`, `iwl_mvm_load_d3_fw()`, `iwl_mvm_get_bios_tables()`, `iwl_mvm_sar_select_profile()`, `iwl_mvm_get_sar_geo_profile()`, `iwl_mvm_ppag_send_cmd()`, `iwl_mvm_send_recovery_cmd()`, `iwl_mvm_mfu_assert_dump_notif()`, and `iwl_mvm_rx_mfuart_notif()`.
- `struct iwl_mvm_alive_data` records SKU ID and alive validity while waiting for `UCODE_ALIVE_NTFY`.
- Firmware command payloads include TX antenna config, RSS config, DQA enable, PHY configuration, init extended config, NVM complete, LTR, reduced TX power, geo SAR, PPAG, TAS, LARI, SGOM, recovery, and UATS commands.
- Persistent state touched includes `mvm->fwrt`, `mvm->status`, `mvm->queue_info`, `mvm->nvm_data`, `fw_id_to_mac_id`, `fw_id_to_link_sta`, `last_quota_cmd`, `rfkill_safe_init_done`, and `fw_product_reset`.

## Control Flow

- `iwl_mvm_load_ucode_wait_alive()` sets the firmware image, registers an alive notification wait, starts transport firmware, validates alive status, records debug/error table pointers, loads PNVM, initializes queue metadata, marks firmware running, and flushes stale BSS data for legacy API.
- `iwl_run_init_mvm_ucode()` handles split INIT firmware flows, NVM read/load, RF-kill-safe early exit, TX antenna and PHY calibration commands, and PHY DB calibration waits. Unified firmware redirects to `iwl_run_unified_mvm_ucode()`.
- `iwl_mvm_load_rt_fw()` bridges INIT to regular firmware for non-unified devices, while unified devices run regular firmware directly and complete init/NVM setup inside the unified path.
- `iwl_mvm_up()` is the main runtime bring-up sequence: start hardware, load runtime firmware, configure debug/shared memory, smart FIFO, antennas, PHY DB, Bluetooth, SOC latency, regulatory LARI, RX/RSS, station maps, DQA, aux STA, thermal, LTR, power, MCC, scan, recovery, time sync, PTP, PPAG, SAR/geo SAR, SGOM, TAS, LED, UATS, RFI, and MEI state.
- `iwl_mvm_load_d3_fw()` is the narrower WoWLAN firmware path that starts WoWLAN image, sends antenna/PHY setup, resets station mappings, and adds the legacy aux STA if needed.

## Dependencies

- Transport and firmware runtime layers: `iwl_trans_start_hw()`, `iwl_trans_start_fw()`, `iwl_trans_fw_alive()`, `iwl_trans_stop_device()`, `iwl_fwrt_*`, notification waits, debug collection, PNVM, paging, and PHY DB.
- BIOS/ACPI/UEFI regulatory data helpers for PPAG, SAR, geo SAR, TAS, LARI DSM/WBEM, UATS, SGOM, PHY filters, ECKV, and GUID lock status.
- MVM subsystems for Smart FIFO, Bluetooth coexistence, thermal, power, MCC, scan, station allocation, PTP, time sync, LED, MEI, and RFI.
- Kernel networking, DMI, endian, allocation, and lockdep primitives.

## Integration Points

- This is the central dependency for device open/restart paths that need firmware running before mac80211 interfaces can be configured.
- It integrates hardware transport, firmware ABI command versions, platform regulatory policy, and mac80211-visible capabilities.
- Recovery flow connects firmware error logs to `FW_ERROR_RECOVERY_CMD` and can force station disconnects if the recovery blob is rejected.
- Regulatory and power settings are gathered before or during bring-up and sent to firmware before normal operation.

## Risks

- Bring-up ordering is critical: many later commands assume alive, PNVM, NVM, PHY, and station maps are already initialized.
- RF-kill and product-reset paths intentionally exit early or trigger platform reset; changing error handling can break recovery or leave transport state inconsistent.
- Firmware command versions for SAR, PPAG, TAS, LARI, and geo SAR have different struct sizes and field meanings, so ABI drift is a major risk.
- BIOS table absence is often non-fatal, while malformed or contradictory tables can be logged and skipped; treating all failures alike would regress valid systems.
- Error paths must stop the device and clear notification waits without leaving firmware-running status or stale buffers.

## Test/Build Signals

- Build signal: this file exercises many firmware API structs and command IDs, so compile failures often expose ABI header mismatches.
- Bring-up signal: successful `iwl_mvm_up()` logs runtime uCode started after configuring RX/RSS, station maps, scan, power, regulatory, and LED sync.
- Failure signals include alive timeout, invalid alive status, NVM read failure, PHY calibration timeout, RSS/DQA command errors, SAR/PPAG command errors, and runtime firmware debug collection.
- Targeted tests should cover unified and non-unified firmware, RF-kill during INIT, WoWLAN firmware loading, hardware restart recovery with error DB update, and systems with missing/invalid ACPI regulatory tables.
