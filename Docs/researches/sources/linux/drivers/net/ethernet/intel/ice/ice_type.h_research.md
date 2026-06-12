# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_type.h

## Purpose
`ice_type.h` is a central hardware/software type definition header for the ice driver. It defines common constants, enums, capability structures, link/PHY/NVM/flash metadata, scheduler and DCB models, mailbox overflow tracking, PTP/TSPLL capability state, the top-level `struct ice_hw`, port statistics, and switch action types.

## Important APIs/data structures
Inline helpers include `ice_is_tc_ena()`, `round_up_64bit()`, and `ice_round_to_num()`. Major enums cover AQ resources, flow control, FEC, MAC/media/VSI types, reset requests, filter ptypes, TSPLL frequency/source, SyncE clock outputs, flash bank selection, scheduler aggregation/rate-limit types, DCB modes, mailbox snapshot states, global link topology, and switch forwarding actions. Key structures include `ice_hw_common_caps`, `ice_ts_func_info`, `ice_ts_dev_info`, `ice_hw_func_caps`, `ice_hw_dev_caps`, `ice_phy_info`, `ice_port_info`, `ice_switch_info`, `ice_sched_node`, `ice_dcbx_cfg`, `ice_qos_cfg`, `ice_mbx_snapshot`, `ice_ptp_hw`, `ice_hw`, `ice_eth_stats`, and `ice_hw_port_stats`.

## Control flow
The header itself is declarative, but it shapes control flow throughout the driver. Capability parsing fills `ice_hw_func_caps` and `ice_hw_dev_caps`; TSPLL code consumes `ice_ts_func_info`; Tx scheduler code walks `ice_sched_node` trees; DCB and queue-selection code reads `ice_qos_cfg`; switch rule code uses `ice_sw_fwd_act_type`; reset and NVM paths branch on reset and flash-bank enums.

## Dependencies
It includes generated and hardware-specific ice headers (`ice_hw_autogen.h`, `ice_lan_tx_rx.h`, `ice_flex_type.h`, `ice_protocol_type.h`, control queue and sideband definitions), libie firmware logging, Linux wait queues, DSCP support, xarray/list/mutex-style kernel infrastructure, and many AdminQ register/structure definitions.

## Integration points
Almost every driver subsystem depends on this header: AdminQ, link/PHY, NVM, PTP, TSPLL, Tx/Rx queues, RSS, Flow Director, switch filters, scheduler/devlink rate, DCB/LLDP, mailbox/VF handling, and hardware statistics.

## Risks
Because this is a shared type hub, layout or enum changes can break many translation units and hardware contracts. `struct ice_hw` stores persistent device state, locks, queues, capability data, package metadata, tunnel tables, RSS/FDir state, and PTP fields; accidental initialization omissions can cascade. Several macros encode firmware API versions and Shadow RAM offsets and must remain consistent with firmware.

## Test/build signals
Build signals are broad: the driver should compile without missing generated definitions or structure member conflicts. Runtime signals include correct capability discovery, link and NVM reporting, TSPLL initialization using parsed fields, scheduler topology setup, DCB/DSCP behavior, switch filter actions, mailbox malicious-VF detection state transitions, RSS/FDir operation, and accurate hardware statistics collection.
