# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_dcb.c

## Purpose

`hclge_dcb.c` implements Data Center Bridging support for the HNS3 PF driver. It bridges Linux DCBNL/IEEE ETS/PFC and mqprio offload requests into the driver's traffic-manager state, hardware scheduling configuration, buffer allocation, pause configuration, RSS mapping, and client down/up notifications.

## Important APIs/Data Structures

- Public entry point: `hclge_dcb_ops_set(struct hclge_dev *hdev)`, which installs `hns3_dcb_ops` on PF vport `kinfo` when DCB is supported.
- `hns3_dcb_ops` provides `.ieee_getets`, `.ieee_setets`, `.ieee_getpfc`, `.ieee_setpfc`, `.ieee_setapp`, `.ieee_delapp`, `.getdcbx`, `.setdcbx`, and `.setup_tc`.
- ETS conversion helpers: `hclge_ieee_ets_to_tm_info()` and `hclge_tm_info_to_ieee_ets()` translate between `struct ieee_ets` and `hdev->tm_info`.
- Validation helpers: `hclge_dcb_common_validate()`, `hclge_ets_tc_changed()`, `hclge_ets_sch_mode_validate()`, `hclge_ets_validate()`, and `hclge_mqprio_qopt_check()`.
- Reconfiguration helpers: `hclge_map_update()`, `hclge_notify_down_uinit()`, `hclge_notify_init_up()`, `hclge_sync_mqprio_qopt()`, and `hclge_config_tc()`.
- Core state touched: `hclge_dev::tm_info`, `hclge_dev::dcbx_cap`, `hnae3_handle::kinfo.tc_info`, `hnae3_handle::kinfo.dscp_prio`, and `hclge_vport::nic.kinfo.tc_map_mode`.

## Control Flow

`hclge_ieee_setets()` first rejects unsupported DCBX modes or active mqprio, validates TC count, priority-to-TC mappings, TSA modes, and ETS bandwidth totals, then detects whether the hardware queue map changes. If the map changes it notifies the client down and uninitializes it, flushes TM configuration, updates scheduler state and ETS weights, rebuilds TM/pause/buffer/RSS hardware state through `hclge_map_update()`, and brings the client back up. If only DWRR weights change, it updates DWRR hardware without a full map rebuild.

`hclge_ieee_setpfc()` computes the hardware PFC TC bitmap from user priorities, updates TM PFC state, programs pause behavior, brings the client down, flushes TM, reallocates buffers, unflushes TM, and brings the client back up while preserving the last error from the required cleanup/recovery steps.

`hclge_ieee_setapp()` and `hclge_ieee_delapp()` manage DSCP application mappings via `dcb_ieee_setapp()`/`dcb_ieee_delapp()`, update `dscp_prio`, reprogram DSCP-to-TC or priority-to-TC mappings, and roll back DCB application state on hardware programming failure.

`hclge_setup_tc()` implements channel-mode mqprio offload. It rejects changes before NIC registration or while ETS is active, validates queue layout, marks destroy/active state, performs the same down/uninit and init/up sequence, and rolls back TC state if applying the new configuration fails.

## Dependencies

The file includes `hclge_main.h`, `hclge_dcb.h`, `hclge_tm.h`, and `hnae3.h`. It depends on DCBNL structures (`ieee_ets`, `ieee_pfc`, `dcb_app`), Linux netdev logging and DCB helpers, hclge TM helpers, pause/buffer/RSS helpers, client notification callbacks, and HNAE3 feature/capability constants.

## Integration Points

The main integration point is the PF vport's `hnae3_knic_private_info::dcb_ops`, which exposes this implementation to the upper networking stack. The implementation also coordinates with the NIC client through `hclge_notify_client()`, with traffic-manager hardware through `hclge_tm_*()` helpers, with RSS through `hclge_comm_rss_indir_init_cfg()` and `hclge_rss_init_hw()`, and with DCB application storage through Linux DCB helpers.

## Risks

DCB changes are disruptive because they can require client down/uninit and TM flush operations. Validation must prevent TC maps that exceed `tc_max`, refer to disabled TCs, or need more queues than allocated. ETS bandwidth has a strict 100 percent total when ETS TCs exist, and zero ETS bandwidth is rejected because hardware would treat it as strict priority. PFC updates mutate state before some hardware calls, so failed hardware programming can leave software and hardware partially diverged. mqprio teardown failure is intentionally not fully rolled back and remains active until reset.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_HNS3_DCB` and type compatibility with DCBNL and HNAE3 operations. Runtime signals include successful `dcbnl` ETS/PFC get/set operations, mqprio channel offload setup/teardown, DSCP app set/delete rollback behavior, client down/up notifications without ring uninit failures, and stable traffic after TC map changes. Debug logs from `netif_dbg()` and device errors are important signals for rejected configurations.
