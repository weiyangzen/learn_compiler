# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_common.h

## Purpose

`ice_common.h` declares the common hardware/firmware API shared across the ICE driver. It exposes initialization, reset, control queue, Admin Queue, resource, capability, queue context, PHY/link, RSS, scheduler, RDMA, CGU/DPLL, I2C/GPIO, statistics, replay, LLDP, and firmware feature helpers implemented primarily in `ice_common.c`.

The header also defines common constants used by the implementation and its callers, including Admin Queue retry timing, FEC sideband register offsets, and CGU register/bitfield definitions.

## Important APIs/Data Structures

- Initialization/reset/control queues: `ice_init_hw()`, `ice_deinit_hw()`, `ice_check_reset()`, `ice_reset()`, `ice_create_all_ctrlq()`, `ice_init_all_ctrlq()`, `ice_shutdown_all_ctrlq()`, `ice_destroy_all_ctrlq()`, `ice_clean_rq_elem()`.
- Admin Queue and resources: `ice_aq_send_cmd()`, `ice_sq_send_cmd()`, `ice_fill_dflt_direct_cmd_desc()`, `ice_aq_get_fw_ver()`, `ice_aq_send_driver_ver()`, `ice_aq_q_shutdown()`, `ice_acquire_res()`, `ice_release_res()`, `ice_alloc_hw_res()`, `ice_free_hw_res()`, `ice_aq_alloc_free_res()`.
- Capabilities and NVM-derived state: `ice_get_caps()`, `ice_set_safe_mode_caps()`, `ice_aq_list_caps()`, `ice_discover_dev_caps()`, `ice_is_generic_mac()`, `ice_clear_pf_cfg()`, netlist presence helpers, firmware support helpers, and link default override helpers.
- Queue contexts and scheduler: `ice_write_rxq_ctx()`, `ice_read_rxq_ctx()`, `ice_pack_txq_ctx()`, `ice_read_txq_ctx()`, `ice_write_txq_ctx()`, `ice_pack_txtime_ctx()`, `ice_aq_set_txtimeq()`, `ice_get_lan_q_ctx()`, `ice_ena_vsi_txq()`, `ice_dis_vsi_txq()`, `ice_cfg_vsi_lan()`, `ice_cfg_vsi_rdma()`, `ice_ena_vsi_rdma_qset()`, `ice_dis_vsi_rdma_qset()`, `ice_aq_cfg_lan_txq()`.
- Link/PHY: `ice_get_link_status()`, `ice_update_link_info()`, `ice_aq_get_phy_caps()`, `ice_aq_set_phy_cfg()`, `ice_aq_get_link_info()`, `ice_aq_set_link_restart_an()`, `ice_aq_set_mac_cfg()`, `ice_aq_set_event_mask()`, `ice_aq_set_mac_loopback()`, `ice_aq_set_port_id_led()`, `ice_aq_get_port_options()`, `ice_aq_set_port_option()`, `ice_aq_sff_eeprom()`, `ice_get_phy_lane_number()`.
- Flow control, FEC, and speed utilities: `ice_caps_to_fc_mode()`, `ice_caps_to_fec_mode()`, `ice_set_fc()`, `ice_cfg_phy_fc()`, `ice_phy_caps_equals_cfg()`, `ice_copy_phy_caps_to_cfg()`, `ice_cfg_phy_fec()`, `ice_is_phy_caps_an_enabled()`, `ice_is_100m_speed_supported()`, `ice_get_link_speed_based_on_phy_type()`, `ice_update_phy_type()`, `ice_get_link_speed()`, `ice_aq_get_fec_stats()`.
- RSS: `ice_aq_get_rss_lut()`, `ice_aq_set_rss_lut()`, `ice_aq_get_rss_key()`, `ice_aq_set_rss_key()`.
- CGU/DPLL/clock and topology access: `ice_sbq_rw_reg()`, CGU pin/DPLL/get-info helpers, recovered clock helpers, `ice_read_cgu_reg()`, `ice_write_cgu_reg()`, I2C helpers, PCA9575 helpers, GPIO helpers.
- Miscellaneous: `ice_aq_get_sensor_reading()`, `ice_stat_update40()`, `ice_stat_update32()`, `ice_sched_query_elem()`, `ice_replay_vsi()`, `ice_replay_post()`, LLDP helpers, health status configuration.

The header relies on data structures from included ICE and libie headers: `struct ice_hw`, `struct ice_port_info`, `struct ice_ctl_q_info`, `struct libie_aq_desc`, `struct ice_sq_cd`, `struct ice_rlan_ctx`, `struct ice_tlan_ctx`, `struct ice_txtime_ctx`, `struct ice_hw_dev_caps`, `struct ice_hw_func_caps`, `struct ice_aqc_*` command payloads, `struct ice_vsi`, and queue/context buffer typedefs.

## Control Flow

Callers typically enter through high-level helpers declared here. Probe paths call hardware initialization and capability discovery functions. Link-management paths query PHY/link capabilities, copy active PHY caps to set-config structures, adjust flow-control/FEC/speed fields, and issue set-phy or restart-autoneg commands. Datapath setup code writes Rx contexts directly and uses Tx queue scheduler functions to add or remove Tx queues.

Admin Queue flows are normalized around descriptors and optional buffers. Callers prepare a command-specific structure, or use a wrapper that does so, and submit through `ice_aq_send_cmd()`/`ice_sq_send_cmd()`. Sideband register flows use `ice_sbq_rw_reg()` or the CGU-specific wrappers.

The queue scheduler API declared here creates a layered flow: configure VSI queue capacity per TC, enable individual LAN or RDMA queues/qsets, retrieve queue context by VSI/TC/handle, and disable queues during stop or reset. Reset replay helpers restore RSS, filters, and aggregation state after hardware reset.

## Dependencies

This header includes `<linux/bitfield.h>`, `ice.h`, `ice_type.h`, `ice_nvm.h`, `ice_flex_pipe.h`, `ice_parser.h`, `<linux/avf/virtchnl.h>`, `ice_switch.h`, and `ice_fdir.h`. Those dependencies provide core driver state, firmware command types, NVM/TLV access types, parser/flex-pipe data, VF virtchnl definitions, switch/filter structures, and Flow Director definitions.

Because it is a broad common header, it creates a wide include surface. Modules including it gain declarations for hardware initialization, firmware commands, PHY/link state, queue contexts, scheduler operations, and topology access. That breadth makes prototype stability important: changes here can force rebuilds or expose type dependency problems across many ICE modules.

## Integration Points

`ice_common.h` is the public common-layer contract for the rest of the driver. `ice_base.c` uses it for queue context packing/writes, Tx queue enable/disable, Tx-time queue setup, and link status queries. Probe/remove code uses hardware initialization and teardown. Link, ethtool, DCB, LLDP, PTP, RDMA, SR-IOV, switch/filter, and reset/replay code use specialized subsets of the declarations.

The constants at the top integrate with `ice_common.c` FEC and CGU code. FEC register macros encode sideband register addresses for per-port corrected/uncorrected counters and receiver IDs. CGU macros define register offsets and bitfields used by clock/1588/PTP-related code.

## Risks

The header is large and cross-cutting. Adding includes or declarations can increase compile coupling and expose unrelated modules to type or macro conflicts. Removing or changing a prototype can break many callers, including feature-specific code that may only compile under certain kernel configs.

Several declarations expose low-level firmware contracts directly, such as raw AQ command buffers, queue context buffers, and topology register access. Callers must pass correctly sized buffers, valid VSI handles, valid logical ports, and initialized `struct ice_hw`/`struct ice_port_info` pointers.

Feature support helpers such as firmware API gates and netlist presence checks are part of caller correctness. If callers skip these gates and invoke unsupported CGU, LLDP, link override, or report-default-config commands, firmware may return errors that look like runtime failures rather than unsupported capability.

The FEC and CGU macros encode hardware-specific offsets and bit masks. Incorrect edits could break hardware diagnostics or clock control without obvious compile-time failures.

## Test/Build Signals

The primary build signal is successful compilation of all ICE modules that include this header across feature combinations: DCB, SR-IOV, RDMA, PTP, LLDP, XDP, and different MAC-family support. Sparse or compiler warnings about incompatible pointer types, missing struct declarations, or enum mismatches would indicate header/API drift.

Runtime integration should cover probe/remove, reset/replay, link configuration, queue setup, RSS configuration, LLDP operations, PTP/CGU operations, RDMA queue setup when enabled, and topology/I2C/GPIO access on supported hardware. Header-level health is shown by callers using these declarations without private duplicate prototypes or direct firmware descriptor reimplementation.
