# Research: sources/linux/drivers/firewire/core-topology.c

## Purpose
This file converts FireWire self-ID packets from bus resets into an in-memory topology tree, detects created/updated/lost/link-state node events, updates topology map CSR data, and schedules bus-manager work after resets.

## Important APIs/Data Structures
The main exported APIs are `fw_destroy_nodes()` and `fw_core_handle_bus_reset()`. Internal helpers include `fw_node_create()`, `update_hop_count()`, `build_tree()`, `for_each_fw_node()`, `report_lost_node()`, `report_found_node()`, `move_tree()`, `update_tree()`, and `update_topology_map()`. `struct fw_node` is defined in `core.h` and populated here with port links, speeds, hop counts, link state, and node IDs.

## Control Flow
On bus reset, `fw_core_handle_bus_reset()` updates card generation/node ID/reset state under `card->lock`, builds a fresh topology tree from self-ID sequences, increments color markers, reports all nodes as found for a first topology or diffs against the previous topology for later resets, then schedules bus-manager work. Tree construction walks self-ID sequences in PHY order, counts parent/child/not-connected ports, verifies parent consistency, links child nodes through a stack, records local/root/IRM nodes, detects beta repeaters and mismatched gap counts, and computes hop counts. The topology CSR map is updated separately under `card->topology_map.lock`.

## Dependencies
It depends on PHY packet helper definitions, self-ID sequence helpers, `fw_node_event()` in `core-device.c`, card locking/state fields, `fw_compute_block_crc()` from `core-card.c`, and trace events. Memory allocation uses `GFP_ATOMIC` because reset handling runs under low-level card contexts.

## Integration Points
Controller drivers call `fw_core_handle_bus_reset()` after self-ID completion. Device discovery consumes `FW_NODE_CREATED`, `FW_NODE_UPDATED`, `FW_NODE_LINK_ON`, `FW_NODE_LINK_OFF`, `FW_NODE_INITIATED_RESET`, and `FW_NODE_DESTROYED` via `fw_node_event()`. Transaction code serves the generated topology map through a CSR address handler.

## Risks
Invalid or inconsistent self-ID data can leave topology rebuild failed; the FIXME notes a bus reset should be issued in that case. Tree diffing assumes port counts match for comparable nodes and warns otherwise. Refcounting through `for_each_fw_node()` and color markers is delicate under reset churn. `update_topology_map()` uses `card->root_node->node_id`; if topology build failed and root is invalid, callers could dereference bad state.

## Test/Build Signals
Build signals are successful compilation with PHY/self-ID helper headers. Runtime signals include correct node creation/removal after hotplug, stable `CSR_TOPOLOGY_MAP` reads, bus-manager rescheduling after topology changes, and trace output for self-ID sequences. Related KUnit self-ID tests in the directory can validate packet sequence helpers that this file relies on.
