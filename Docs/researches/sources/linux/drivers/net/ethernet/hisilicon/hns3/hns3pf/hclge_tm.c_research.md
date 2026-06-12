# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.c

## Purpose

`hclge_tm.c` implements HNS3 PF traffic management programming. It initializes and updates scheduler topology, priority/TC/PG/qset/queue mappings, port/PG/priority/qset shapers, DWRR weights, scheduler modes, pause and PFC settings, backpressure mappings, DSCP/priority-to-TC mappings, and debug/query helpers for those hardware settings.

## Important APIs and Data Structures

- Initialization/setup APIs: `hclge_tm_schd_init()`, `hclge_tm_init_hw()`, `hclge_tm_schd_setup_hw()`, `hclge_pause_setup_hw()`, and `hclge_tm_vport_map_update()`.
- Update APIs: `hclge_tm_prio_tc_info_update()`, `hclge_tm_schd_info_update()`, `hclge_tm_pfc_info_update()`, `hclge_reset_tc_config()`.
- Pause/PFC APIs: `hclge_mac_pause_en_cfg()`, `hclge_pfc_pause_en_cfg()`, `hclge_pause_addr_cfg()`, `hclge_mac_pause_setup_hw()`, `hclge_pfc_rx_stats_get()`, and `hclge_pfc_tx_stats_get()`.
- Mapping APIs: `hclge_up_to_tc_map()`, `hclge_dscp_to_tc_map()`, internal PG-to-priority, qset-to-priority, queue-to-qset, and backpressure qset group programming.
- Shaper APIs: `hclge_tm_port_shaper_cfg()`, `hclge_tm_qs_shaper_cfg()`, and internal PG/priority shaper programming for committed/peak buckets.
- DWRR and scheduler APIs: `hclge_tm_dwrr_cfg()` and internal PG/priority/qset weight and scheduler-mode programming.
- Query APIs expose qset/priority/PG/port counts, mappings, weights, scheduler modes, and shaper parameters.
- `hclge_shaper_para_calc()` computes hardware IR parameters from a Mbps rate, scheduler level, and max device rate.

## Control Flow

Scheduler initialization sets default flow control to full pause, validates scheduler mode, initializes PG and TC structures, updates vport queue/RSS/TC information, initializes DSCP-to-priority mapping, and programs hardware. Hardware setup runs in a fixed sequence: map user priorities and DSCPs to TCs, configure PG/qset/queue mappings, configure port/PG/priority shapers, configure DWRR weights, configure scheduler modes, and finally disable TM flush if supported.

The mapping path differs by `hdev->tx_sch_mode`. TC-based mode maps PGs to priority bits and maps vport qsets to TCs/priorities. VNET-based mode maps qsets to vport ids as priorities and treats each vport as a scheduler priority. In both modes, queues are mapped to qsets based on each vport's `tc_info` offsets/counts.

Vport information update recalculates RSS size and queue counts. PF vport can use multiple TCs, while VF vports are forced to one TC and assigned qset offsets after the PF's TC qsets. MQPRIO-active PF configuration is respected when calculating TQP offsets/counts.

Pause setup programs pause frame parameters, MAC pause enable bits based on flow-control mode, then, for DCB-capable devices, programs PFC and qset backpressure mappings. PFC mode is selected based on PFC enablement, TC count, device version, and the last non-PFC flow-control mode.

Query helpers are mostly one-command read paths: they set the relevant id in a descriptor, send a read command, decode little-endian payloads, and return the requested field.

## Dependencies

- Includes `linux/etherdevice.h`, `hclge_cmd.h`, `hclge_main.h`, and `hclge_tm.h`.
- Uses HCLGE firmware opcodes for scheduler mapping, weights, shapers, pause/PFC, QoS mapping, TM nodes, TM flush, and backpressure.
- Depends on `hdev->ae_dev->dev_specs.max_tm_rate`, `dev_version`, `hdev->tx_sch_mode`, `hdev->tm_info`, `hdev->vport[]`, and `hdev->rss_cfg`.
- Uses helper predicates such as `hnae3_dev_dcb_supported()` and `hnae3_ae_dev_tm_flush_supported()`.
- Uses common RSS initialization helper `hclge_comm_rss_indir_init_cfg()` when TC config is reset.

## Integration Points

- PF probe and reset paths call scheduler initialization and hardware setup.
- DCB, mqprio, PFC, pause, and ethtool/private-flag paths update `tm_info` and re-run relevant setup.
- VF/vport setup uses `hclge_tm_vport_map_update()` after queue allocation changes.
- Mailbox and SR-IOV policy paths can indirectly trigger qset shaper updates through VF max TX rate configuration.
- Debug/diagnostic paths call the query helpers to expose hardware traffic-management state.
- MAC statistics updated elsewhere feed PFC stats getters through offsets into `struct hclge_mac_stats`.

## Risks

- `hclge_shaper_para_calc()` has several rounding and loop paths; rate zero is allowed for some callers but can produce edge behavior if not intended by the hardware mode.
- Scheduler programming order matters. Mapping, shaper, DWRR, and scheduler mode commands must remain coordinated with firmware expectations.
- TC-based and VNET-based scheduling have different topology assumptions. Incorrect `tx_sch_mode`, `num_pg`, qset offsets, or vport counts can produce invalid hardware commands.
- VF vports are forced to one TC, so future multi-TC VF support would require changes in RSS sizing, qset mapping, and mailbox-reported queue info.
- Backpressure grouping changes when `num_tqps > HCLGE_TQP_MAX_SIZE_DEV_V2`; group/mask calculations must stay aligned with qset id encoding.
- Some initialization tolerates `-EOPNOTSUPP` for PFC on GE MAC only during initial setup, but later failures are fatal.
- Query helpers trust caller-provided ids; higher-level debug code should validate qset, queue, PG, and priority ranges.

## Test and Build Signals

- Compile should cover all traffic-management opcodes and descriptor overlays from `hclge_tm.h`.
- Runtime probe/reset should successfully run `hclge_tm_schd_init()` and `hclge_tm_init_hw()` for both supported scheduler modes.
- DCB/PFC tests should verify pause mode transitions, PFC enable bitmaps, PFC stats extraction, and GE MAC `-EOPNOTSUPP` tolerance during init.
- MQPRIO/TC tests should verify user-priority and DSCP mapping, queue-to-qset mapping, RSS size updates, and TC reset behavior.
- Rate-limit tests should verify port and qset shaper programming at zero, max, and representative intermediate rates.
- Debug tests should compare query helper results against recently programmed scheduler, weight, mapping, and shaper values.
