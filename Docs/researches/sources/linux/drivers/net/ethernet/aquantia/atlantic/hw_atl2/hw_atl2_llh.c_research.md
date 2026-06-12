# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_llh.c

## Purpose
This file implements ATL2 low-level hardware register helpers. Each function wraps a specific register or bitfield write/read so higher-level ATL2 code can configure RPF, RSS, VLAN tags, TX scheduling, interrupt moderation, launch-time control, action resolver records, and firmware shared-buffer handshakes without open-coded register addresses.

## Important APIs/Data Structures
The public functions mirror prototypes in `hw_atl2_llh.h`: `hw_atl2_rpf_redirection_table2_select_set`, `hw_atl2_rpf_rss_hash_type_set`, `hw_atl2_rpf_new_enable_set`, `hw_atl2_new_rpf_rss_redir_set`, `hw_atl2_tps_tx_pkt_shed_tc_data_weight_set`, `hw_atl2_rpf_act_rslvr_record_set`, `hw_atl2_mif_shared_buf_get`, `hw_atl2_mif_shared_buf_write`, `hw_atl2_mif_shared_buf_read`, and boot/interrupt helpers for the MIF/MCP interface.

## Control Flow
Most helpers perform one register access using `aq_hw_write_reg_bit`, `aq_hw_write_reg`, `aq_hw_read_reg`, or `aq_hw_read_reg_bit`. Shared-buffer helpers iterate over consecutive dword registers. `hw_atl2_init_launchtime` reads the FPGA version and selects a launch-time clock ratio based on version thresholds.

## Dependencies
The implementation depends on `hw_atl2_llh_internal.h` for addresses, masks, and shifts, and on `aq_hw_utils.h` for register access primitives. It expects the caller to handle ordering, error aggregation, semaphore ownership, and feature policy.

## Integration Points
`hw_atl2.c` uses these helpers for RX filtering, ART, RSS, QoS, and interrupt moderation. `hw_atl2_utils.c` and `hw_atl2_utils_fw.c` use the MIF boot and shared-buffer helpers for firmware reset and host/firmware communication.

## Risks
Because the functions are thin wrappers, any wrong address or shift in the internal header directly writes the wrong hardware field. Shared-buffer reads and writes have no bounds checks; callers must pass valid offsets and lengths. Launch-time version thresholds are hard-coded and may be stale for new FPGA revisions.

## Test/Build Signals
Build validates prototypes and register macro names. Runtime signals include successful firmware shared-buffer exchange, correct RSS redirection, working VLAN/promiscuous filtering, correct TX rate scheduling behavior, and absence of MMIO error flags after ATL2 initialization.
