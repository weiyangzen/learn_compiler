# Research: sources/linux/include/linux/vmstat.h

## Purpose
This header exposes VM statistics accounting helpers for zone, node, NUMA, lruvec, and event counters. It provides lightweight per-CPU event increments, atomic global state reads, SMP/UP stat modification paths, folio/page helpers, and vmstat name lookup helpers.

## Important APIs/data structures
- `struct reclaim_stat` summarizes reclaim observations such as dirty/writeback pages, pageouts, activation counts, unmap failures, lazyfree failures, and demotions.
- `enum vm_stat_item` defines global dirty threshold and memmap counters.
- `struct vm_event_state` contains per-CPU `event[NR_VM_EVENT_ITEMS]` when `CONFIG_VM_EVENT_COUNTERS` is enabled.
- Global arrays `vm_zone_stat`, `vm_node_stat`, and `vm_numa_event` hold atomic aggregate counters.
- Key helpers include `count_vm_event(s)`, `zone_page_state_add()`, `node_page_state_add()`, `global_*_page_state()`, `zone_page_state_snapshot()`, page/folio stat modifiers, lruvec stat modifiers, and text-name accessors.

## Control flow
Fast paths update per-CPU or atomic counters without heavy synchronization. On SMP, differential counters are periodically folded through vmstat maintenance paths; on UP, inline functions update atomic zone/node/global counters directly. Readers fetch global atomic state and clamp negative transient values to zero in SMP builds. Folio helpers route accounting through the owning zone or pgdat.

## Dependencies
The header depends on percpu support, `mmzone.h` for zone/node stat enums and structures, `vm_event_item.h` for event indexes, atomics, static keys, and VM debug warnings. NUMA support depends on `CONFIG_NUMA` and the `vm_numa_stat_key`.

## Integration points
Memory management, reclaim, fault handling, NUMA balancing, lruvec/memcg accounting, `/proc/vmstat`, and sysfs/stat reporting consume these helpers. The `vmstat_text` table must match zone, NUMA, node, global, and event item ordering.

## Risks
Event counters are intentionally racy and must not be used for correctness decisions. Byte-accounted node items require conversion to pages in some global paths; incorrect units can skew statistics. The SMP differential model can temporarily go negative, so readers must use provided helpers instead of raw atomic reads when they need clamping semantics.

## Test/build signals
Build configurations should cover `CONFIG_VM_EVENT_COUNTERS`, NUMA, SMP/UP, memcg, and debug TLB/VMA stats. Runtime signals include sane `/proc/vmstat` names and values, counter changes during reclaim/fault/migration workloads, and successful CPU hotplug folding.
