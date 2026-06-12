# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils.h

## Purpose
This header defines the ATL2 host/firmware shared-buffer ABI and declares ATL2 firmware utility entry points. It maps firmware input and output buffers into C structs so the driver can configure link, WoL, pause, cable diagnostics, request policy, and read version, link status, capabilities, statistics, health, and filter capabilities.

## Important APIs/Data Structures
Important input structures include `link_options_s`, `link_control_s`, `sleep_proxy_s`, `pause_quanta_s`, `request_policy_s`, and `fw_interface_in`. Important output structures include `transaction_counter_s`, `version_s`, `link_status_s`, `device_link_caps_s`, `lkp_link_caps_s`, `statistics_s`, `filter_caps_s`, `management_status_s`, and `fw_interface_out`. Public functions are `hw_atl2_utils_initfw`, `hw_atl2_utils_soft_reset`, `hw_atl2_utils_get_fw_version`, and `hw_atl2_utils_get_action_resolve_table_caps`; `aq_a2_fw_ops` is externally declared.

## Control Flow
The header has no executable flow. Its struct layout drives offset-based reads and writes in `hw_atl2_utils_fw.c`; compile-time alignment checks there depend on these fields being dword-aligned where required.

## Dependencies
It includes `aq_hw.h` for hardware types and uses Linux integer types and packed attributes through the kernel include environment. Consumers rely on this ABI matching the firmware image exactly.

## Integration Points
`hw_atl2_utils_fw.c` uses this header as the authoritative shared-buffer schema. `hw_atl2.c` reads `filter_caps_s` to reserve action resolver table entries. The wider driver consumes translated link rates, EEE masks, statistics, and firmware version data.

## Risks
Bitfield layout and packing are compiler- and ABI-sensitive. Any firmware ABI revision can make offsets or field meanings stale. The output `transaction_counter_s` protocol is only effective if all multiword fields are read through the safe read helper. Sensitive key material is not stored here, but sleep proxy and management data include network identity state.

## Test/Build Signals
Build catches some offset and alignment issues through consumers' `BUILD_BUG_ON_MSG` checks. Runtime signals include valid firmware version decoding, stable stats reads without transaction mismatch timeouts, correct link speed/EEE translation, and correct action resolver base/count values.
