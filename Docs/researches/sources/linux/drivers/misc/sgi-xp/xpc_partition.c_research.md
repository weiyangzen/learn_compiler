# Research: sources/linux/drivers/misc/sgi-xp/xpc_partition.c

## Purpose

This file implements common XPC partition discovery and reserved-page handling. It locates local and remote reserved pages, maintains NASID masks, scans the machine for remote partitions, handles activation/deactivation state transitions, and provides partition-to-NASID lookup.

## Important APIs/Data Structures

- Globals include `xpc_exiting`, `xpc_rsvd_page`, local `xpc_part_nasids`, exported `xpc_mach_nasids`, NASID mask sizes, and `xpc_partitions`.
- `xpc_kmalloc_cacheline_aligned()` allocates cacheline-aligned buffers for remote copies.
- `xpc_setup_rsvd_page()` initializes the local reserved page and NASID mask pointers.
- `xpc_get_remote_rp()` copies and validates a remote reserved page header and partition NASID mask.
- `xpc_discovery()` scans regions/NASIDs and requests activation for discovered partitions.
- `xpc_deactivate_partition()`, `xpc_mark_partition_active()`, `xpc_mark_partition_inactive()`, and disengagement helpers manage partition activation state.
- `xpc_initiate_partid_to_nasids()` copies a remote partition's NASID mask for callers.

## Control Flow

Setup locates the local reserved page using an architecture hook seeded by the current CPU's NASID, maps it through XP address helpers, normalizes older SAL fields, records mask sizes and pointers, lets arch code fill XPC-specific fields, and finally sets `ts_jiffies` to advertise initialization.

Discovery allocates a cacheline-aligned remote reserved-page buffer and a discovered NASID bitmap. It walks regions and even NASIDs, skips local or absent NASIDs, fetches remote reserved pages, validates version and partition IDs, tracks already discovered remote NASIDs, and calls the arch activation request hook.

Deactivation moves the partition to `DEACTIVATING`, sends a remote deactivation request, starts a disengage timer, and calls `xpc_partition_going_down()` to disconnect channels. Disengagement either observes the remote side disengaged or times out and asks arch code to assume disengagement.

## Dependencies

The file depends on Linux device, hardirq, slab, timer/jiffies helpers through included XPC definitions, UV hub headers, and the XP platform hooks for remote copies and address conversion. It relies on `xpc_arch_ops` for reserved-page lookup/setup, activation requests, heartbeat/deactivation requests, and engagement state.

## Integration Points

`xpc_main.c` calls setup/teardown, discovery, activation, and deactivation helpers. `xpc_channel.c` is invoked during partition teardown through `xpc_partition_going_down()`. XP clients use partition-to-NASID lookup through the XPC interface installed in main. UV-specific code supplies the architecture hooks that make reserved pages and GRU message queues usable.

## Risks

Reserved page version and SAL layout compatibility are critical; incorrect mask sizes or pointer calculations corrupt cross-partition discovery. `xpc_initiate_partid_to_nasids()` forms a remote address with `XPC_RP_PART_NASIDS(part->remote_rp_pa)`, so remote reserved-page address semantics must match the macro's byte-offset assumptions. Deactivation timers can force assumed disengagement, which is necessary for progress but risks masking a slow remote side.

## Test/Build Signals

Build signals include resolved XP platform hooks and XPC arch operations. Runtime signals include nonzero local `xpc_rsvd_page->ts_jiffies`, valid NASID masks, discovery logging remote partitions, successful `xpSuccess` from remote reserved-page copies, partition activation requests, and deactivation completing without lingering engagement bits.
