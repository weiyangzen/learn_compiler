# Research: sources/linux/include/linux/hugetlb_cgroup.h

## Purpose
This header defines the hugetlb cgroup accounting interface. It tracks HugeTLB page usage and reservation usage per hstate and per node, stores charge ownership in hugetlb folios and reservation maps, exposes event counters, and provides stubs when hugetlb cgroup support is disabled.

## Important APIs/Data Structures
`enum hugetlb_memory_event` currently defines `HUGETLB_MAX` and the event count. `struct hugetlb_cgroup_per_node` holds usage per hstate for a node. `struct hugetlb_cgroup` embeds `cgroup_subsys_state`, page counters for actual and reserved huge pages, local and hierarchical event counters, cgroup file handles, and flexible per-node state. Inline helpers get or set the actual or reserved hugetlb cgroup stored in a hugetlb folio. Exported functions charge, commit, uncharge, migrate, and initialize cgroup files for both actual folios and reservations.

## Control Flow
A typical allocation path charges a cgroup with `hugetlb_cgroup_charge_cgroup()` or the reserved variant, then commits the charge to a folio once allocation succeeds. Error and free paths uncharge the folio, cgroup, reservation counter, or reservation file region. Reservation maps duplicate and release CSS references around copy and teardown using the inline reference helpers. Migration moves cgroup ownership from old to new folio through `hugetlb_cgroup_migrate()`.

## Dependencies
The header depends on `mmdebug.h`, folio hugetlb fields, `page_counter`, `cgroup_subsys_state`, `cgroup_file`, and `HUGE_MAX_HSTATE` from HugeTLB configuration. It is active only under `CONFIG_CGROUP_HUGETLB`.

## Integration Points
It integrates with `struct resv_map` and `struct file_region` from `hugetlb.h`, hugetlb folio allocation/free paths, cgroup filesystem event files, reservation accounting for private and shared mappings, and migration.

## Risks
Risks center on mismatched charge/commit/uncharge paths, CSS lifetime leaks in reservation maps, and confusing actual-page accounting with reservation accounting. Inline folio access asserts `folio_test_hugetlb()`, so misuse on normal folios is a correctness bug. Disabled builds return success or no-op, which can mask untested accounting behavior.

## Test/Build Signals
Build with `CONFIG_CGROUP_HUGETLB` both enabled and disabled. Runtime checks should cover cgroup limits, reservation limits, shared mapping uncharge, private mapping teardown, migration, cgroup event increments, and absence of CSS reference leaks.
