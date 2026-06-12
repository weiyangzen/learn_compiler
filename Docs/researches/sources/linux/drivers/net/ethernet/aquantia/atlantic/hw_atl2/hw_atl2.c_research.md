# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2.c

## Purpose
This file defines the ATL2 hardware implementation for AQC113, AQC115C, and AQC116C devices. It provides board capability descriptors and the `hw_atl2_ops` hardware operations table, layering ATL2-specific traffic-class, RSS, action-resolver, VLAN, interrupt moderation, and firmware initialization behavior over shared Atlantic B0 ring and offload routines.

## Important APIs/Data Structures
Important exports are `hw_atl2_caps_aqc113`, `hw_atl2_caps_aqc115c`, `hw_atl2_caps_aqc116c`, and `hw_atl2_ops`. Internal helpers include `hw_atl2_hw_reset`, `hw_atl2_hw_init`, `hw_atl2_hw_qos_set`, `hw_atl2_hw_rss_set`, `hw_atl2_hw_init_tx_tc_rate_limit`, `hw_atl2_hw_init_new_rx_filters`, `hw_atl2_act_rslvr_table_set`, `hw_atl2_hw_vlan_set`, and `hw_atl2_hw_interrupt_moderation_set`. The file uses `struct hw_atl2_priv` for the action resolver table base and cached stats.

## Control Flow
Reset performs an ATL2 firmware soft reset, clears private state, and puts firmware into `MPI_RESET`. Initialization asks firmware for action resolver table capacity, initializes launch-time settings, configures TX and RX paths, writes the MAC address, requests link speed and `MPI_INIT`, applies QoS, RSS, hash settings, and offloads, then enables interrupts. Packet-filter and VLAN changes update new RPF action resolver records before delegating common filter work. Interrupt moderation computes per-ring TX/RX timer control words from fixed or auto tables and writes all ATL2 ring registers.

## Dependencies
This file depends on common Aquantia abstractions (`aq_hw_s`, `aq_nic_cfg_s`, `aq_ring_s`), ATL B0 helpers for rings/offloads/MAC programming, ATL LLH register writers, ATL2 LLH register writers, and `hw_atl2_utils` firmware helpers.

## Integration Points
PCI or device ID tables can point to the exported ATL2 caps and ops. The netdev path invokes `hw_atl2_ops` through the common driver core. Firmware integration occurs through `self->aq_fw_ops`, while the action resolver integrates hardware filters, VLAN steering, multicast configuration, PCP-to-TC mapping, and RSS queue selection.

## Risks
Action resolver writes require a firmware semaphore; timeout leaves filters partially programmed. Queue-to-TC mapping assumes 4 or 8 TC modes only. Rate limiting divides by link speed and depends on valid TC arrays in `aq_nic_cfg_s`. VLAN queue assignment treats `0xFF` as no queue steering. Auto interrupt moderation indexes speed tables through the current link rate and depends on a valid speed index.

## Test/Build Signals
Build signals are successful compilation of ATL2 with B0 helpers. Runtime signals include successful `hw_prepare` and `hw_init`, traffic on all configured queues, correct VLAN/promiscuous filtering, RSS distribution across traffic classes, usable TC min/max rate limits, and stable interrupt moderation after link speed changes.
