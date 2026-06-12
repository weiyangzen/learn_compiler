# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/commands.h

## Purpose

`commands.h` is the DVM firmware uCode API contract for Intel AGN devices. It defines command IDs, notification IDs, packed command and response payloads, bit masks, table indexes, and endian-aware constants shared between the driver and firmware.

The file explicitly states that it should contain uCode API definitions, while hardware definitions and driver implementation definitions belong elsewhere. It has little executable control flow; its significance is binary layout compatibility with firmware.

## Important APIs/Data Structures

Major command ID groups include:

- Alive/error: `REPLY_ALIVE`, `REPLY_ERROR`, `REPLY_ECHO`.
- RXON/QoS: `REPLY_RXON`, `REPLY_RXON_ASSOC`, `REPLY_QOS_PARAM`, `REPLY_RXON_TIMING`.
- Station/security/TX: `REPLY_ADD_STA`, `REPLY_REMOVE_STA`, `REPLY_TXFIFO_FLUSH`, `REPLY_WEPKEY`, `REPLY_TX`, `REPLY_TX_LINK_QUALITY_CMD`.
- Scan and channel switch: `REPLY_SCAN_CMD`, scan notifications, `REPLY_CHANNEL_SWITCH`, `CHANNEL_SWITCH_NOTIFICATION`.
- Power/statistics/RF kill: `POWER_TABLE_CMD`, `REPLY_STATISTICS_CMD`, `STATISTICS_NOTIFICATION`, `REPLY_CARD_STATE_CMD`, `CARD_STATE_NOTIFICATION`.
- Calibration: `CALIBRATION_CFG_CMD`, calibration notifications, `SENSITIVITY_CMD`, `REPLY_PHY_CALIBRATION_CMD`.
- RX: `REPLY_RX_PHY_CMD`, `REPLY_RX_MPDU_CMD`, `REPLY_RX`, `REPLY_COMPRESSED_BA`.
- Coexistence and PAN/WoWLAN: WiMAX coexistence commands, Bluetooth coexistence commands, WIPAN commands, D3/WoWLAN commands.

Important structures and constants include:

- Queue/FIFO constants such as `IWL_MIN_NUM_QUEUES`, `IWL_DEFAULT_CMD_QUEUE_NUM`, `IWL_IPAN_CMD_QUEUE_NUM`, `IWL_TX_FIFO_*`, and `IWL_IPAN_MCAST_QUEUE`.
- Rate encoding masks such as `RATE_MCS_RATE_MSK`, `RATE_MCS_HT_MSK`, `RATE_MCS_CCK_MSK`, `RATE_MCS_HT40_MSK`, `RATE_MCS_SGI_MSK`, and antenna masks `RATE_MCS_ANT_*`.
- Power and antenna payloads: `struct tx_power_dual_stream`, `struct iwlagn_tx_power_dbm_cmd`, and `struct iwl_tx_ant_config_cmd`.
- Firmware alive/error payloads: `struct iwl_error_event_table`, `struct iwl_alive_resp`, and `struct iwl_error_resp`.
- RXON payloads and flags: `struct iwl_rxon_cmd`, `struct iwl_rxon_assoc_cmd`, `struct iwl_rxon_time_cmd`, RX chain masks, RXON flags, filter flags, and channel mode definitions.
- QoS payloads: `struct iwl_ac_qos`, `struct iwl_qosparam_cmd`, and `AC_NUM`.
- Station payloads: station IDs, station/key flags, `struct iwl_keyinfo`, `struct sta_id_modify`, `struct iwl_addsta_cmd`, add/remove station responses, and scheduler queue masks.
- Calibration payloads: sensitivity table indexes, enhanced sensitivity constants, `struct iwl_sensitivity_cmd`, `struct iwl_enhance_sensitivity_cmd`, calibration config bitmaps, `struct iwl_calib_hdr`, flexible `struct iwl_calib_cmd`, temperature and crystal commands, and chain-noise gain/reset commands.
- Miscellaneous payloads for LEDs, coexistence, Bluetooth, WoWLAN key/pattern state, and WiPAN scheduling/NoA.

Almost all firmware-facing payload structures are marked `__packed` and use fixed-width integer types, with little-endian fields represented as `__le16`, `__le32`, and `__le64`.

## Control Flow

The file defines command and notification vocabulary used by control flow elsewhere:

1. Driver code constructs one of these packed structures.
2. The command ID from the top-level enum selects the firmware operation.
3. Fields are populated with little-endian values and bit masks from this file.
4. A command helper such as `iwl_dvm_send_cmd()` or `iwl_dvm_send_cmd_pdu()` sends the payload.
5. Firmware responses and notifications are interpreted using the matching structures and status masks from this file.

Important sequencing constraints are documented in comments:

- `REPLY_ALIVE` indicates runtime firmware readiness and carries event/error log pointers.
- `REPLY_RXON` tunes the radio and can clear station-dependent firmware state, requiring station and TX power tables to be rebuilt.
- `REPLY_ADD_STA` configures firmware station table entries that must exist before normal BSS/AP/IBSS traffic.
- Chain-noise calibration expects statistics from associated-network beacons and then sends gain deltas via `REPLY_PHY_CALIBRATION_CMD`.
- Sensitivity commands update firmware working tables and DSP state through `SENSITIVITY_CMD_CONTROL_WORK_TABLE`.

## Dependencies

The header includes `linux/ieee80211.h` and `linux/types.h`.

It depends on kernel integer/endian annotations and common macros such as `BIT`, `ETH_ALEN`, `IWL_MAX_TID_COUNT`, `cpu_to_le16()`, and `cpu_to_le32()` made available through the broader build include environment.

It is consumed by the DVM implementation files, including calibration and debugfs code, and by headers such as `agn.h` and `calib.h`.

## Integration Points

- Firmware transport integration: every `iwl_host_cmd` payload and many RX notification parsers depend on these command IDs and struct layouts.
- mac80211 integration: station, QoS, rate, aggregation, RXON, and key structures translate mac80211 state into firmware state.
- Calibration integration: `calib.c` relies on sensitivity indexes, enhanced table sizes, calibration headers, and chain-noise gain command layout.
- Debugfs integration: `debugfs.c` prints command names, RXON flags, statistics structures, TX status reasons, and calibration state whose definitions are rooted in this ABI header.
- Power/WoWLAN integration: D3, wakeup filters, RSC/TSC, TKIP, KCK/KEK, and WoWLAN status structures define suspend/resume firmware exchange.
- Coexistence integration: WiMAX and Bluetooth coexistence command/notification payloads bridge radio sharing logic with firmware.

## Risks

- This file is binary ABI. Changing field order, packing, size, endian type, or command ID values can break firmware communication even if the C code still compiles.
- Many masks are pre-converted with `cpu_to_le16()` or `cpu_to_le32()`. Mixing CPU-endian and little-endian masks incorrectly can produce invalid firmware values.
- Some command IDs overlap by firmware generation or alias, such as `REPLY_TX_POWER_DBM_CMD_V1` and `TX_ANT_CONFIGURATION_CMD` both using `0x98`; callers must choose payloads based on device/API context.
- Comments document lifecycle constraints such as RXON clearing station tables; ignoring them in implementation can create runtime failures that are not visible at compile time.
- Flexible payloads such as `struct iwl_calib_cmd` require careful allocation and length calculation by callers.
- Large command coverage makes accidental unrelated churn high risk because many driver modules include this header.

## Test/Build Signals

- Build signals include successful compilation of all DVM source files that include `commands.h`, with no packed-struct or endian-type warnings.
- ABI-sensitive validation should include `sizeof()`/layout expectations where available in existing kernel build checks, especially for firmware command payloads.
- Runtime signals include firmware alive parsing, RXON command acceptance, station add/remove success statuses, scan notifications, statistics notifications, sensitivity and PHY calibration command acceptance, and WoWLAN command success on supported devices.
- Debug output that prints command names, RX/TX statistics, calibration tables, and RXON flags is a useful indirect signal that the command IDs and structures match firmware data.
