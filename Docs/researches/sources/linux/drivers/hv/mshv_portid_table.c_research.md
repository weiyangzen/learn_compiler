# Research: sources/linux/drivers/hv/mshv_portid_table.c

## Purpose
This file provides a small IDR-backed table for Hyper-V port IDs used by MSHV doorbell ports. It maps integer port IDs to `struct port_table_info` so interrupt-time doorbell delivery can recover the callback and callback data.

## Important APIs/Data Structures
- `PORTID_MIN` and `PORTID_MAX` define the allocated ID range.
- `port_table_idr` is the global IDR storing port metadata.
- `mshv_portid_alloc()` inserts a caller-owned `struct port_table_info` and returns the allocated port ID.
- `mshv_portid_lookup()` copies table information for a port ID.
- `mshv_portid_free()` removes and frees one entry.
- `mshv_port_table_fini()` removes any remaining entries at module exit.

## Control Flow
Allocation locks the IDR, allocates an ID in the configured range, and unlocks. Lookup uses `idr_find()` inside an RCU read section and copies the record to the caller-provided output. Free removes the entry under the IDR lock, waits for an RCU grace period, and frees the entry. Final cleanup iterates any remaining entries and schedules them through `kfree_rcu()`.

## Dependencies
The file depends on Linux IDR, allocation, memory, and type headers, `asm/mshyperv.h`, and local `mshv_root.h` for `struct port_table_info`.

## Integration Points
`mshv_synic.c` allocates entries in `mshv_register_doorbell()`, looks them up in `mshv_doorbell_isr()`, and frees them in `mshv_unregister_doorbell()`. `mshv_root_main.c` calls `mshv_port_table_fini()` during module exit.

## Risks
Lookup copies data after finding a pointer under RCU, so entry freeing must respect RCU grace periods. Callers must not free a `port_table_info` after successful allocation; ownership transfers to the table. Final cleanup should only run when no doorbell ISR can still use the table.

## Test/Build Signals
Build success validates IDR API availability and the `port_table_info` layout. Runtime signals include unique positive doorbell IDs, successful lookup in SynIC doorbell interrupt handling, no warnings on free, and an empty table after normal unregister paths.
