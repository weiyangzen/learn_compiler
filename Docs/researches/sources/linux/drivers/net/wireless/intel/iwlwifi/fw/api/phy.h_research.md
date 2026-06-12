# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/phy.h

## Purpose

This header defines PHY operation firmware commands and notifications for thermal/voltage measurement, CT kill, CTDP power budget control, temperature threshold reporting, geographic TX power offsets, platform antenna gain, and AP TX power constraints.

## Important APIs/Data Structures

- `enum iwl_phy_ops_subcmd_ids` maps PHY group commands and notifications including DTS measurement trigger/notification, CTDP config, temperature thresholds, per-chain offsets, PPAG, AP TX power constraints, and CT kill.
- DTS measurement uses `enum iwl_dts_measurement_flags`, `iwl_dts_measurement_cmd`, `iwl_ext_dts_measurement_cmd`, `iwl_dts_measurement_notif_v1`, current `iwl_dts_measurement_notif`, and `iwl_dts_measurement_resp`.
- Thermal kill and power budget use `ct_kill_notif`, `enum iwl_ctdp_cmd_operation`, and `iwl_ctdp_cmd`.
- Temperature reporting uses `IWL_MAX_DTS_TRIPS` and `temp_report_ths_cmd`.

## Control Flow

The driver sends a DTS measurement trigger or extended DTS control command, then receives a response/notification with temperature, voltage, and optionally threshold index. It can configure temperature trip thresholds and CTDP budget operations. Firmware asynchronously sends CT kill notifications when thermal protection triggers. Other PHY subcommands referenced in the enum are defined in related headers, especially power-related structures.

## Dependencies

The header includes Linux types and bit helpers. It has no local include dependency, but the command IDs refer to structures declared in this file and related power/regulatory headers.

## Integration Points

This file integrates with thermal management, platform power budgeting, regulatory/power-limit programming, firmware notification dispatch, and recovery paths for CT kill events. DTS and CTDP data feed device health and power policy logic.

## Risks

Thermal structures are packed firmware ABI, so unit/field mistakes can cause wrong throttling or missed CT kill handling. Extended DTS modes allow overwriting/reporting behavior and need careful mode selection. Threshold arrays must respect `IWL_MAX_DTS_TRIPS`.

## Test/Build Signals

Build signal is compilation of PHY operation command users. Runtime signals include sensible DTS temperatures, threshold notifications at configured trip points, CT kill notification handling, and accepted CTDP start/stop/report commands.
