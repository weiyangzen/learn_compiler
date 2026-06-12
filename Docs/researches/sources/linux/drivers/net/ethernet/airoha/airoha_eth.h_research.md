# Research: sources/linux/drivers/net/ethernet/airoha/airoha_eth.h

## Purpose
`airoha_eth.h` is the shared private interface for the Airoha Ethernet driver family in this subset. It defines common SoC limits, QDMA and GDM port state, PPE flow-offload table layouts, hardware statistics containers, MMIO access wrappers, and cross-file function prototypes used by the PPE, NPU-facing offload code, debugfs support, and the main Ethernet driver outside this work item.

## Important APIs and Data Structures
Key constants size the hardware resources: `AIROHA_MAX_NUM_GDM_PORTS`, `AIROHA_MAX_NUM_QDMA`, `AIROHA_NUM_TX_RING`, `AIROHA_NUM_RX_RING`, `PPE_SRAM_NUM_ENTRIES`, `PPE_STATS_NUM_ENTRIES`, `PPE_DRAM_NUM_ENTRIES`, and `PPE_ENTRY_SIZE`. These constants are consumed by the PPE table allocator, queue setup code, and register programming paths.

The QDMA side is represented by `struct airoha_queue_entry`, `struct airoha_queue`, `struct airoha_tx_irq_queue`, `struct airoha_irq_bank`, and `struct airoha_qdma`. These structures hold descriptor memory, skb/page-pool state, NAPI instances, interrupt masks, and the owning `struct airoha_eth`.

The port and device topology is represented by `struct airoha_gdm_port`, `struct airoha_eth_soc_data`, and `struct airoha_eth`. `struct airoha_eth` is the root object tying together FE registers, QDMA instances, GDM ports, PPE state, optional NPU pointer under RCU, reset controls, SoC data, and global flow-table state.

PPE flow offload uses `struct airoha_foe_entry` as an 80-byte hardware entry with bridge, IPv4, DS-Lite, and IPv6 interpretations. Supporting structures include `struct airoha_foe_mac_info_common`, `struct airoha_foe_mac_info`, `struct airoha_foe_bridge`, `struct airoha_foe_ipv4_tuple`, `struct airoha_foe_ipv4`, `struct airoha_foe_ipv4_dslite`, `struct airoha_foe_ipv6`, `struct airoha_flow_data`, and `struct airoha_flow_table_entry`.

The exported internal APIs include FE/QDMA MMIO helpers (`airoha_rr`, `airoha_wr`, `airoha_rmw` plus `airoha_fe_*` and `airoha_qdma_*` macros), port helpers (`airoha_get_fe_port`, `airoha_is_valid_gdm_port`), and PPE hooks such as `airoha_ppe_init`, `airoha_ppe_deinit`, `airoha_ppe_setup_tc_block_cb`, `airoha_ppe_check_skb`, `airoha_ppe_foe_get_entry`, and `airoha_ppe_foe_entry_get_stats`.

## Control Flow
This header has no runtime control flow, but it defines the contracts that drive runtime flow in the implementation files. Packet descriptors and QDMA queues feed packets into GDM ports. PPE-capable packets are described by `airoha_foe_entry` layouts and tracked in hash-table backed `airoha_flow_table_entry` objects. The PPE code installs flow rules, commits them to SRAM/DRAM-backed FOE tables, updates stats, and exposes entries through debugfs.

Inline helpers provide small control decisions: `airoha_qdma_get_txq()` maps queue IDs to physical TX rings, `airoha_is_lan_gdm_port()` treats GDM1 as the LAN/DSA-facing port, and `airoha_is_7581()` / `airoha_is_7583()` branch SoC-specific behavior.

## Dependencies
The header depends on kernel networking and device infrastructure: debugfs, etherdevice, netdevice, reset controls, DSA helpers, iopoll, and the public Airoha offload API in `linux/soc/airoha/airoha_offload.h`. It also depends on register definitions from `airoha_regs.h` in implementation files, though this header itself avoids including that file.

## Integration Points
`airoha_ppe.c` consumes the FOE, flow-table, PPE, and root Ethernet structures. `airoha_ppe_debugfs.c` consumes the FOE layouts and exported PPE accessors. `airoha_npu.c` integrates through the `struct airoha_npu` and `struct airoha_npu_ops` references provided by the public offload API and by this driver's root `struct airoha_eth` pointer. Main Ethernet code outside this subset is expected to fill QDMA/GDM structures, initialize ports, and call PPE init/deinit.

## Risks
The FOE entry overlays are tightly coupled to hardware layout and the fixed `PPE_ENTRY_SIZE`; any field movement changes DMA-visible ABI. Several fields use host-endian integers even when representing network addresses after conversion, so call sites must preserve the expected byte order. `struct airoha_flow_table_entry` must keep `data` last because it contains a flexible-array view through `struct airoha_foe_entry`. The global lock and RCU contracts are declared elsewhere, so misuse of these shared structures can create races in PPE flow install/removal and stats paths.

## Test and Build Signals
Build coverage comes from compiling the Airoha Ethernet and offload objects that include this header. Useful signals include sparse/endian warnings around FOE tuple writes, struct size assumptions for `struct airoha_foe_entry`, debugfs entry reads, tc flower offload install/remove paths, and runtime probing on EN7581/AN7583 variants because `num_ppe` and SoC version influence table sizing and stats support.
