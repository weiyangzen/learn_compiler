# Research: sources/linux/drivers/net/ethernet/airoha/airoha_ppe_debugfs.c

## Purpose
`airoha_ppe_debugfs.c` exposes Airoha PPE FOE table state through debugfs. It provides read-only views for all non-empty entries and for bound entries only, formatting flow type, state, tuples, L2 rewrite data, raw control words, and accumulated stats.

## Important APIs and Data Structures
The main API is `airoha_ppe_debugfs_init(struct airoha_ppe *ppe)`, which creates a top-level `ppe` debugfs directory and two files: `entries` and `bind`.

Display helpers operate on `struct airoha_foe_entry`, `struct airoha_foe_mac_info_common`, and `struct airoha_foe_stats64`. `airoha_debugfs_ppe_print_tuple()` prints IPv4 or IPv6 tuple endpoints. `airoha_ppe_debugfs_foe_show()` iterates through `airoha_ppe_get_total_num_entries()`, fetches entries using `airoha_ppe_foe_get_entry()`, and fetches counters through `airoha_ppe_foe_entry_get_stats()`.

## Control Flow
Opening `entries` calls the generated show function that invokes `airoha_ppe_debugfs_foe_show(..., false)`. Opening `bind` calls the same formatter with `bind = true`. The formatter skips invalid entries, optionally filters to `AIROHA_FOE_STATE_BIND`, decodes packet type from `ib1`, chooses the right tuple layout, formats original and translated endpoints when applicable, selects L2/data/ib2 fields based on IPv4 versus IPv6 layout, reads stats, reconstructs MAC addresses from split fields, and prints one line per entry.

## Dependencies
This file depends on debugfs, seq_file show helpers, IP address formatters, `FIELD_GET`, and Airoha PPE accessors declared in `airoha_eth.h`. It is only built when `CONFIG_DEBUG_FS` selects the real `airoha_ppe_debugfs_init()` path; otherwise the header supplies a no-op inline.

## Integration Points
The only direct integration point is `airoha_ppe_init()`, which calls `airoha_ppe_debugfs_init()` after FOE and flow hash tables are initialized. `airoha_ppe_deinit()` removes `eth->ppe->debugfs_dir`. The debugfs reader relies on `airoha_ppe_foe_get_entry()` to handle SRAM shadow refresh under the PPE lock.

## Risks
Debugfs output decodes hardware overlays and may show misleading fields if an entry type is unknown or partially updated. Iterating all entries can be expensive because SRAM-backed entries require register reads. The debugfs directory name is a simple global `ppe`, so multiple devices could collide depending on debugfs behavior and device topology. Formatting source MAC for IPv6/bridge-like layouts uses the common source-high field and may show encoded SMAC IDs rather than literal MAC bytes when hardware uses that mode.

## Test and Build Signals
Build signals include compiling with `CONFIG_DEBUG_FS=y` and with it disabled to ensure the inline fallback is used. Runtime signals include `/sys/kernel/debug/ppe/entries` and `/sys/kernel/debug/ppe/bind` existing after PPE init, readable output without NULL dereferences, bound flow lines matching tc offload activity, and stats fields remaining zero or increasing according to NPU stats support.
