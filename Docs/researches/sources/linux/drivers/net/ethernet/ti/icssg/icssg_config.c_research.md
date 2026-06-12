# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_config.c

## Purpose
`icssg_config.c` programs the ICSSG firmware-facing configuration space for EMAC, switch, and HSR offload modes. It initializes MII/MII_G registers, hardware queues, shared-memory packet descriptors, MSMC buffer pools, VLAN/FDB tables, port-state commands, speed/IPG state, and firmware management messages.

## Important APIs and Data Structures
Key exported APIs are `icssg_config_ipg()`, `icssg_config()`, `icssg_set_port_state()`, `icssg_config_half_duplex()`, `icssg_config_set_speed()`, `icssg_send_fdb_msg()`, `icssg_fdb_add_del()`, `icssg_fdb_lookup()`, `icssg_vtbl_modify()`, `icssg_get_pvid()`, `icssg_set_pvid()`, `icssg_init_emac_mode()`, `icssg_init_fw_offload_mode()`, and `emac_fdb_flow_id_updated()`.

The local `struct map` and `hwq_map` describe MIIG hardware queues and shared-memory packet descriptor ranges. Firmware-facing data comes from `struct icssg_buffer_pool_cfg`, `struct icssg_rxq_ctx`, `struct icssg_r30_cmd`, `struct mgmt_cmd`, `struct mgmt_cmd_rsp`, `struct prueth_vlan_tbl`, and `struct prueth_fdb_slot`.

## Control Flow
`icssg_config()` is the central per-port setup path. It clears the firmware DRAM config region, initializes MIIG queues, derives initial speed and duplex from the PHY interface, enables global ICSSG configuration bits, selects MII/RGMII mode, chooses normal or firmware-offload MII TX setup, writes IPG and RGMII settings, configures PRU/RTU transfer and constant-table state, writes RX flow IDs, initializes MSMC buffer pools for EMAC or forwarding modes, and clears R30 command slots.

Queue initialization resets TX, recycle, port, host, and special queues, then writes zeroed normal or special packet descriptors into shared RAM and pushes their addresses into MIIG hardware queues. Buffer setup partitions MSMC memory differently for EMAC and offload modes: EMAC disables forwarding pools and uses fewer local-injection pools, while switch/HSR mode allocates forwarding, local-injection, host express/preemptible, and drop buffers.

Port commands are sent through `icssg_set_port_state()`. It validates the enum, serializes with `emac->cmd_lock`, writes a four-word R30 bitmask command to firmware DRAM, and polls until firmware resets all words to `EMAC_NONE`. FDB management builds a firmware message, pops a command descriptor from a shared hardware queue, copies command data after the firmware-owned link word, pushes it to firmware, waits up to 20 seconds for a response queue entry, copies the response, and returns the descriptor.

## Dependencies
This file depends on `regmap`, `iopoll`, PRUSS remoteproc helper APIs, MII/MII_G register definitions from `icssg_mii_rt.h`, memory offsets from `icssg_switch_map.h`, and core driver state from `icssg_prueth.h`. Firmware behavior is a hard dependency: queue numbers, shared-memory layout, FDB hash layout, R30 command words, and response statuses must match ICSSG firmware.

## Integration Points
`icssg_prueth.c` calls `icssg_config()` during common firmware startup and uses the speed, PVID, VLAN table, FDB, and port-state APIs for link changes, multicast filtering, bridge mode, HSR offload, and AF_XDP queue reconfiguration. `icssg_switchdev.c` uses the FDB, VLAN, PVID, and port-state APIs to offload bridge objects. `icssg_prueth_sr1.c` reuses speed/IPG and queue management helpers where SR1 is compatible.

## Risks
The code assumes 64 KiB alignment for MSMC buffer pools; misaligned SRAM allocation aborts configuration. VLAN IDs are treated as 8-bit values in exported APIs, so callers must filter larger VIDs before indexing shared VLAN tables. Firmware queue pop returns `-EINVAL` for both empty and invalid queues, so callers must distinguish expected empty conditions by context. R30 commands can time out if firmware is not running or if another path bypasses `cmd_lock`. The FDB sequence counter is a single byte and is incremented without a wider global lock beyond each message path.

## Test and Build Signals
Build coverage comes from the TI ICSSG Ethernet driver and its references to exported symbols. Runtime signals include successful netdev open, link-up speed changes, bridge VLAN/FDB programming, `netdev_err()` messages for unsupported speed or command timeout, and ethtool statistics after traffic. Useful functional tests are EMAC bring-up, switch bridge add/remove, VLAN add/delete, multicast/MDB operations, HSR offload enablement, and link-speed transitions at 10/100/1000 Mbps.
