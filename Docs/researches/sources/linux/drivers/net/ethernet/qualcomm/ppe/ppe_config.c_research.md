# Research: sources/linux/drivers/net/ethernet/qualcomm/ppe/ppe_config.c

## Purpose
This file programs the IPQ9574 PPE hardware after reset. It configures buffer management, queue management, schedulers, service codes, counters, RSS hash settings, queue-to-ring mapping, bridge/VSI defaults, and port-level resources.

## Important APIs/Data Structures
- Local config structures describe BM ports, QM queues, scheduler BM/QM arbitration, port scheduler nodes, and per-port resources.
- Public helpers include `ppe_queue_scheduler_set()`, `ppe_queue_ucast_base_set()`, `ppe_queue_ucast_offset_pri_set()`, `ppe_queue_ucast_offset_hash_set()`, `ppe_port_resource_get()`, `ppe_sc_config_set()`, `ppe_counter_enable_set()`, `ppe_rss_hash_config_set()`, `ppe_ring_queue_map_set()`, and `ppe_hw_config()`.
- Static tables such as `ipq9574_ppe_bm_port_config`, `ipq9574_ppe_qm_queue_config`, scheduler tables, and `ppe_scheduler_res` encode default IPQ9574 layout.
- Register field composition is done with `FIELD_PREP`, `FIELD_GET`, bitmap helpers, and macros from `ppe_regs.h`.

## Control Flow
`ppe_hw_config()` is the top-level sequence. It calls static init functions to configure BM thresholds, QM thresholds, scheduler BM/QM and port nodes, queue destinations, default service code behavior, port counters/MTU/VSI/L2 settings, RSS hash defaults, queue-to-ring maps, and bridge behavior. Each helper writes one or more regmap registers/tables and returns the first negative error to stop initialization.

## Dependencies
The file depends on `ppe.h` for device state, `ppe_config.h` for exported data types/constants, `ppe_regs.h` for register addresses and field macros, and Linux bitmap/bitfield/regmap/device APIs.

## Integration Points
`ppe.c` calls `ppe_hw_config()` during platform probe after clocks and reset. Future PPE/EDMA users can call the public helpers to adjust queue scheduling, resources, service codes, RSS, and ring mappings. Debugfs reads many counters and table addresses configured here.

## Risks
The file is table-driven and hardware-specific; off-by-one ranges or wrong table sizes can write incorrect PPE entries. `ppe_port_resource_get()` permits `port == ppe_dev->num_ports` for the reserved resource, so callers must understand the extra entry. Service-code configuration splits one logical config across ingress, egress, L2, and tunnel tables; partial regmap failures can leave inconsistent behavior. The default queue/resource layout is fixed for IPQ9574 and not abstracted for other PPE revisions.

## Test/Build Signals
Build signal is successful linkage with `ppe.c` and `ppe_debugfs.c`. Runtime signals include `ppe_hw_config()` returning zero, no `"PPE BM config error"` or similar device errors, usable debugfs counters, and traffic following expected queue, RSS, service-code, and counter behavior on IPQ9574.
