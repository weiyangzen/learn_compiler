# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.h

## Purpose

`hclge_tm.h` defines the firmware command payloads, bit masks, shaper field helpers, constants, and public APIs for HNS3 PF traffic management. It is the contract between higher-level PF code and `hclge_tm.c` for scheduler topology, QoS mapping, pause/PFC, shapers, DWRR, backpressure, and debug/query operations.

## Important APIs and Data Structures

- Pause/PFC constants define MAC pause enable bits, default pause timing, PFC disable values, and pause parameter command payloads.
- Scheduler constants define SP/DWRR bits, max rates, PF priority/qset counts, DSCP mapping descriptor count, and TM flush controls.
- Mapping command payloads:
  - `hclge_pg_to_pri_link_cmd`
  - `hclge_qs_to_pri_link_cmd`
  - `hclge_nq_to_qs_link_cmd`
  - `hclge_tqp_tx_queue_tc_cmd`
  - `hclge_bp_to_qs_map_cmd`
- Weight and scheduler-mode payloads:
  - `hclge_pg_weight_cmd`
  - `hclge_priority_weight_cmd`
  - `hclge_qs_weight_cmd`
  - `hclge_ets_tc_weight_cmd`
  - `hclge_pri_sch_mode_cfg_cmd`
  - `hclge_qs_sch_mode_cfg_cmd`
- Shaper payloads:
  - `hclge_pri_shapping_cmd`
  - `hclge_pg_shapping_cmd`
  - `hclge_qs_shapping_cmd`
  - `hclge_port_shapping_cmd`
  - `hclge_tm_shaper_para`
  - `hclge_shaper_ir_para`
- Node query payload `hclge_tm_nodes_cmd` reports base ids and counts for PG/priority/qset/queue resources.
- Field macros `hclge_tm_set_field()` and `hclge_tm_get_field()` pack/unpack shaper IR and burst-size fields.
- Public prototypes expose initialization, setup, update, pause/PFC, stats, shaper, mapping, query, flush, and TC reset operations.

## Control Flow

This header has no executable flow beyond macros. It defines descriptor layouts and function signatures used by `hclge_tm.c`, where setup proceeds through scheduler mapping, shaper configuration, DWRR configuration, scheduler mode programming, flush control, and pause/PFC setup.

## Dependencies

- Includes Linux types and `hnae3.h`.
- Forward declares `struct hclge_dev`, `struct hclge_vport`, and `enum hclge_opcode_type`.
- Command structures are designed to overlay `struct hclge_desc.data`, so they depend on firmware descriptor payload size and endian rules.

## Integration Points

- Included by PF traffic-management implementation and by callers that need TM operations.
- Public APIs are used by probe/reset, DCB/mqprio configuration, pause/PFC configuration, VF rate limiting, debugfs/devlink-style queries, and TC reset flows.
- Descriptor payloads correspond directly to HCLGE firmware opcodes used in `hclge_tm.c`.

## Risks

- Shaper field masks and qset id encoding bits are hardware ABI. Changes must match firmware exactly.
- Several structures include implicit padding/reserved bytes sized for descriptor payloads; reordering or widening fields can break command format.
- The file uses the historical spelling `shapping` in structs/functions to match existing code; renaming would have broad compile impact.
- Query APIs accept raw ids and output pointers; callers are responsible for bounds and null validation.
- `HCLGE_ETHER_MAX_RATE` and device `max_tm_rate` must be interpreted consistently by callers.

## Test and Build Signals

- Compile coverage should detect mismatches between prototypes and `hclge_tm.c`.
- Runtime validation is indirect through successful TM initialization, QoS mapping, pause/PFC setup, qset shaper updates, and debug query command responses.
