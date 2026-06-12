# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/smem.c

## Purpose
This file queries firmware for shared memory configuration and stores normalized TX/RX FIFO sizes in `iwl_fw_runtime`. It supports both older shared-memory notifications and the 22000-plus multi-LMAC format.

## Important APIs/Data Structures
The exported API is `iwl_get_shared_mem_conf`. Internal parsers are `iwl_parse_shared_mem` for the older `struct iwl_shared_mem_cfg_v2` layout and `iwl_parse_shared_mem_22000` for `struct iwl_shared_mem_cfg`. Results are stored in `fwrt->smem_cfg`, especially LMAC count, TX FIFO sizes, RX FIFO sizes, internal TX FIFO address and sizes, and RX FIFO 2 control size.

## Control Flow
`iwl_get_shared_mem_conf` builds a host command with `CMD_WANT_SKB`, selects either `WIDE_ID(SYSTEM_GROUP, SHARED_MEM_CFG_CMD)` when the extended capability exists or legacy `SHARED_MEM_CFG`, sends it through `iwl_trans_send_cmd`, parses the response according to device family, logs success, and frees the response packet. The 22000 parser validates advertised LMAC count, uses notification API version to decide whether `rxfifo2_control_size` is present, and copies per-LMAC FIFO sizes.

## Dependencies
The file depends on `iwl-drv.h`, `fw/runtime.h`, `dbg.h`, `fw/api/commands.h`, `iwl_trans_send_cmd`, `iwl_fw_lookup_notif_ver`, `fw_has_capa`, `iwl_rx_packet_payload_len`, and endian conversion helpers.

## Integration Points
Firmware runtime initialization and op-mode startup call `iwl_get_shared_mem_conf` after firmware is alive enough to respond. Debug dump and TX/RX queue code later use `fwrt->smem_cfg` to size FIFO collection and queue configuration.

## Risks
Malformed firmware responses can advertise too many LMACs or too-short payloads; the code checks these cases but otherwise trusts array sizes from firmware API structures. A command failure due to RF-kill is tolerated without warning, while other failures warn and leave stale or zero SMEM data. Capability and device-family selection must remain aligned with firmware notification layouts.

## Test/Build Signals
Build coverage should include device families below and above 22000. Tests should mock shared-memory responses for legacy, extended, and 22000 layouts, including too many LMACs, missing API-v4 fields, RF-kill command failure, and extended internal TX FIFO capability.
