# Research: sources/linux/arch/sparc/kernel/mdesc.c

## Purpose
This file implements Sun4V machine-description handling. It manages the hypervisor-provided graph of platform metadata, exposes query helpers, supports dynamic updates and notifier clients, populates CPU/cache/topology data, and publishes `/dev/mdesc` for raw userspace access.

## Important APIs and Data Structures
- Binary layout structures: `struct mdesc_hdr` and `struct mdesc_elem`.
- Lifetime wrapper: `struct mdesc_handle` with `refcount_t`, allocator ops, and zombie-list management.
- Query APIs: `mdesc_grab()`, `mdesc_release()`, `mdesc_get_node()`, `mdesc_get_node_info()`, `mdesc_node_by_name()`, `mdesc_get_property()`, `mdesc_next_arc()`, `mdesc_arc_target()`, `mdesc_node_name()`.
- Update/notifier path: `mdesc_register_notifier()`, `mdesc_update()`, and client diff logic in `invoke_on_missing()`.
- CPU/platform population: `sun4v_mdesc_init()`, `report_platform_properties()`, `mdesc_populate_present_mask()`, `mdesc_get_page_sizes()`, and `mdesc_fill_in_cpu_data()`.

## Control Flow
Early boot calls `sun4v_mdesc_init()`, which queries the hypervisor for the machine-description length, allocates aligned storage, fetches the blob, makes it current, initializes ADI support, and reports platform properties such as hostid, stick frequency, and `max-cpus`. During runtime, callers use `mdesc_grab()`/`mdesc_release()` to safely access the current description under reference counting.

Topology and CPU metadata are derived by traversing the machine-description graph. Cache arcs populate cache sizes, back-arcs identify core IDs and shared-cache groupings, and execution-unit nodes derive processor IDs. `mdesc_update()` can fetch a fresh description, swap `cur_mdesc`, compute node additions/removals for supported notifier node types, and retain the old description on a zombie list until final references drain.

Userspace access is provided through `/dev/mdesc`: open grabs a reference, read copies out the raw description bytes, and release drops the reference.

## Dependencies
- Sun4V hypervisor interfaces `sun4v_mach_desc()` and platform-specific queue/page-size constants.
- SPARC CPU topology globals like `cpu_data()`, `trap_block`, and sibling/core map helpers.
- ADI initialization through `mdesc_adi_init()`.
- Generic kernel infrastructure for misc devices, memblock, refcounting, and notifier-style callback lists.

## Integration Points
- `ldc.c` uses machine-description queries to detect logical domaining.
- CPU bring-up and topology code consume the CPU/cache/socket data populated here.
- Notifier clients can register for supported node types such as `"virtual-device-port"` and `"domain-services-port"`.

## Risks
- The structure is a graph with back edges; traversal code must avoid bad assumptions about tree shape.
- Hot-update logic mixes mutexes, spinlocks, refcounts, and zombie handles; lifetime bugs here would be severe.
- `mdesc_get_node()` calls `rel_info_func()` after the loop even when the loop breaks on match, so callers rely on copied comparison state rather than retained heap-backed metadata.

## Test/Build Signals
- `__initcall(mdesc_misc_init)` registers `/dev/mdesc`, while `sun4v_mdesc_init()` is an early arch path rather than a generic initcall.
- Multiple `EXPORT_SYMBOL()` entries show broad reuse across Sun4V subsystems.
- Runtime validation signals include printed platform properties, populated CPU masks, and successful `/dev/mdesc` reads.
