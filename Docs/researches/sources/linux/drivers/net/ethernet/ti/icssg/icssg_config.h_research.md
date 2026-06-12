# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_config.h

## Purpose
`icssg_config.h` defines the firmware ABI structures, queue IDs, buffer sizing constants, command IDs, VLAN/FDB formats, and SR1-specific layout used by the ICSSG Ethernet driver. It is the shared contract between configuration code, switchdev support, SR1 support, and ICSSG firmware memory layouts.

## Important APIs and Data Structures
Important packed structures include `icssg_buffer_pool_cfg`, `icssg_flow_cfg`, `icssg_rxq_ctx`, `icssg_r30_cmd`, `icssg_sr1_config`, `icssg_setclock_desc`, `mgmt_cmd`, `mgmt_cmd_rsp`, `prueth_vlan_tbl`, and `prueth_fdb_slot`.

Important enums and constants include `enum icssg_port_state_cmd`, firmware management headers/types, FDB membership and attribute bits, queue IDs for command/response/timestamp channels, EMAC R30 command words, EMAC/switch MSMC buffer size formulas, SR1 RX flow and management-flow constants, and `enum icssg_ietfpe_verify_states`.

## Control Flow
This header has no executable control flow, but it drives control flow elsewhere. `enum icssg_port_state_cmd` indexes the R30 command bitmask table in `icssg_config.c`; `mgmt_cmd` and `mgmt_cmd_rsp` are serialized through hardware queues; `prueth_vlan_tbl` is directly written in shared RAM; and `icssg_sr1_config` is copied to SR1 shared RAM before firmware boot.

## Dependencies
The header depends indirectly on kernel integer and endian types from files that include it. It also depends on `SIZE_OF_FDB` and `NUMBER_OF_FDB_BUCKET_ENTRIES` from `icssg_switch_map.h` through including order in `icssg_prueth.h` and `icssg_config.c`.

## Integration Points
`icssg_config.c` consumes nearly every definition here for buffer setup, queue management, R30 commands, FDB messages, VLAN tables, PVID handling, and time sync descriptors. `icssg_prueth.c` uses descriptor sizing, RX/TX counts, command queue IDs, default VLAN values, and timestamp descriptor layouts. `icssg_prueth_sr1.c` uses SR1 flow counts, SR1 config layout, shutdown and speed/duplex commands, and buffer sizes.

## Risks
Most structures are `__packed` firmware ABIs; any field reorder, endian change, or size change can break firmware interoperability. Buffer-size macros encode memory partition assumptions shared with `icssg_config.c`, so changing one without the other can overflow or underutilize MSMC SRAM. `MAX_VLAN_ID` in `icssg_prueth.h` is 256 while the comment here mentions 4096 VIDs for the firmware table; caller-side filtering is necessary to avoid mismatched expectations.

## Test and Build Signals
Compile-time signals include structure use through copied firmware descriptors and array indexing by enum values. Runtime validation is indirect: successful firmware boot, command response completion, VLAN/FDB offload behavior, timestamp setclock operation, and absence of shared-memory corruption all indicate this header still matches firmware.
