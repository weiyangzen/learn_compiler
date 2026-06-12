# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/rfi.h

## Purpose

This header defines the firmware Radio Frequency Interference mitigation table ABI. It lets the driver provide or query frequency-to-channel interference mappings and handle firmware deactivation notices.

## Important APIs/Data Structures

- `IWL_RFI_LUT_ENTRY_CHANNELS_NUM` is 15, the per-frequency channel/band mapping capacity.
- `IWL_RFI_LUT_SIZE` is 24 for a full configuration table.
- `IWL_RFI_LUT_INSTALLED_SIZE` is 4 for the firmware-installed/query response table.
- `struct iwl_rfi_lut_entry` maps one frequency to up to 15 channels and their bands.
- `struct iwl_rfi_config_cmd` sends a 24-entry table plus an `oem` selector.
- `enum iwl_rfi_freq_table_status` reports whether the queried table is usable, DVFS is not ready, or RFI is disabled.
- `struct iwl_rfi_freq_table_resp_cmd` returns installed entries and status.
- `struct iwl_rfi_deactivate_notif` reports firmware RFI deactivation with a reason code.

## Control Flow

The driver can send an RFI configuration command with default or OEM-provided LUT data. It may query the active table and inspect `status`; if DVFS is not ready, the caller should retry later. Firmware can asynchronously report RFI deactivation, after which host code should log or adjust feature state.

## Dependencies

The header relies on kernel fixed-width/endian types supplied by the build. It has no local includes.

## Integration Points

It integrates with platform/OEM configuration, DVFS readiness, channel planning, coexistence/interference mitigation, and firmware notification dispatch.

## Risks

The response table is smaller than the configuration table, so consumers must use the correct size constant. Channel and band arrays are parallel arrays and must stay aligned per index. The source comment has typos in the deactivation notification text, but the ABI fields are straightforward.

## Test/Build Signals

Build signal is successful compilation of RFI command users. Runtime signals include accepted RFI table commands, `RFI_FREQ_TABLE_OK` responses after DVFS readiness, correct retry behavior on `RFI_FREQ_TABLE_DVFS_NOT_READY`, and logged deactivation notifications.
