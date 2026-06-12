# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils_fw.c

## Purpose
This file implements ATL2/A2 firmware operations using the typed shared-buffer ABI defined in `hw_atl2_utils.h`. It handles firmware init/deinit, link speed and state, flow control, EEE, link status, permanent MAC address, statistics, temperatures, WoL power state, PHY loopback, firmware version, action resolver caps, and downshift.

## Important APIs/Data Structures
The exported object is `aq_a2_fw_ops`. The file uses macros `hw_atl2_shared_buffer_write`, `hw_atl2_shared_buffer_get`, `hw_atl2_shared_buffer_read`, and `hw_atl2_shared_buffer_read_safe` to access `fw_interface_in` and `fw_interface_out` fields by offset. Important functions include `hw_atl2_shared_buffer_read_block`, `hw_atl2_shared_buffer_finish_ack`, `aq_a2_fw_set_link_speed`, `aq_a2_fw_set_state`, `aq_a2_fw_update_link_status`, `aq_a2_fw_update_stats`, `aq_a2_fw_set_wol_params`, `hw_atl2_utils_get_fw_version`, and `hw_atl2_utils_get_action_resolve_table_caps`.

## Control Flow
Commands read a current input struct, modify fields, write it back, then set the host-finished bit and poll until firmware clears the MCP-finished bit. Multiword output reads use `transaction_id` before and after the read to avoid torn firmware updates. Statistics select A0 or B0 layout based on firmware interface version, apply deltas against `hw_atl2_priv.last_stats`, and combine firmware counters with DMA counters from hardware registers.

## Dependencies
Dependencies include ATL2 shared-buffer LLH functions, common Aquantia register/stat helpers, Linux `readx_poll_timeout_atomic`, link rate masks from `aq_nic`, and WoL constants from the kernel networking stack.

## Integration Points
`hw_atl2_utils.c` selects this ops table for ATL2 firmware. `hw_atl2.c` calls the version and action resolver capability helpers during hardware initialization. Common netdev, ethtool, power management, and link-state paths call these functions through `self->aq_fw_ops`.

## Risks
Shared-buffer access assumes exact struct layout and dword alignment. Single-dword reads are unsafe for multiword fields unless the safe helper is used. Statistics delta logic discards an update if any counter appears to go backward. WoL setup only programs magic packet and link-up wake paths. The firmware acknowledgment timeout path logs warnings but may leave a pending command in firmware.

## Test/Build Signals
Build catches alignment violations through `BUILD_BUG_ON_MSG`. Runtime signals include successful init/deinit acknowledgments, accurate link status and partner masks, stable stats across link transitions, usable temperature readings, WoL wake behavior, and valid firmware filter capability values.
