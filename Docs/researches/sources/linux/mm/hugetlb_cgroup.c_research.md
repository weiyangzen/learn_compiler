# Research: sources/linux/mm/hugetlb_cgroup.c

## Purpose
`hugetlb_cgroup.c` implements the hugetlb cgroup controller. It tracks per-hugepage-size usage and reservation limits, exposes cgroup v1/v2 files, records NUMA usage, charges and uncharges hugetlb folios and reservation maps, and reparents active folio usage when a cgroup goes offline.

## Important APIs/data structures
- `struct hugetlb_cgroup` instances are allocated as cgroup subsystem states and contain per-hstate `page_counter` arrays for actual usage and reservations.
- `root_h_cgroup`, `dfl_files`, and `legacy_files` hold root state and dynamically generated cgroup file definitions.
- `hugetlb_cgroup_charge_cgroup()` and `hugetlb_cgroup_charge_cgroup_rsvd()` charge current task counters before allocation or reservation.
- `hugetlb_cgroup_commit_charge()` and `hugetlb_cgroup_commit_charge_rsvd()` attach charged cgroup state to a folio after allocation succeeds.
- `hugetlb_cgroup_uncharge_folio()`, `hugetlb_cgroup_uncharge_folio_rsvd()`, `hugetlb_cgroup_uncharge_cgroup()`, and `hugetlb_cgroup_uncharge_cgroup_rsvd()` undo charges.
- `hugetlb_cgroup_uncharge_counter()` and `hugetlb_cgroup_uncharge_file_region()` release reservation charges stored in `resv_map` and `file_region` metadata.
- File templates generate v2 names such as `<size>.max`, `<size>.current`, `<size>.rsvd.max`, events, and `numa_stat`, and v1 names such as `<size>.limit_in_bytes`, usage, max usage, failcnt, and reservation variants.

## Control flow
Cgroup allocation creates a `hugetlb_cgroup`, allocates per-node usage arrays, initializes usage and reservation `page_counter`s for each hstate, and links counters hierarchically to the parent. Charging obtains the current task cgroup under RCU, takes a CSS reference, tries the chosen counter, emits a max event on failure, and stores the charged cgroup pointer for later commit or uncharge. Reservation charges keep the CSS reference until the reservation is released.

When allocation succeeds, commit functions run under `hugetlb_lock`, write cgroup pointers into the folio, and update per-node usage for actual pages. Free paths clear the folio cgroup pointer, uncharge the counter, drop CSS references for reservations, and subtract node usage. Offline flow scans all hstate active lists under `hugetlb_lock`, moves folio charges from the dying cgroup to the parent/root, and repeats until no usage remains.

File initialization allocates enough `struct cftype` entries for every hstate, copies template entries, prefixes names with formatted huge page size, encodes hstate index and attribute id in `private`, adjusts event file offsets, registers lockdep keys, and adds default and legacy cftypes to the subsystem.

## Dependencies
The file depends on the cgroup core, `page_counter`, hugetlb folio cgroup accessors, global `hstates[]`, `hugetlb_lock`, hstate iteration, NUMA node state, kernfs open files, and reservation-map structures defined by the hugetlb core.

## Integration points
`hugetlb.c` calls the charge, commit, uncharge, file-region, and migration helpers while reserving pages, faulting folios, freeing folios, and migrating hugetlb state. `hugetlb_init()` calls `hugetlb_cgroup_file_init()` after hstates exist so file names can be generated per huge page size. The cgroup subsystem uses `hugetlb_cgrp_subsys` for CSS allocation, offline, free, and file registration.

## Risks
Reservation CSS references have different lifetime rules from actual folio charges; missing a put leaks cgroups, while premature puts can leave stale reservation metadata. Node usage updates are intentionally non-atomic and rely on `hugetlb_lock`. Offline reparenting loops until counters drain, so active list/counter mismatches can spin. Limit writes must round down to huge page units. The `hugetlb_cgroup_uncharge_file_region()` condition appears delicate because it combines file-region and reservation-map metadata and is only correct if those pointers are populated consistently by reservation code.

## Test/build signals
Build coverage depends on `CONFIG_CGROUP_HUGETLB` and cgroup v1/v2 configurations. Runtime signals include cgroup file creation for every hstate, successful reads and writes of max/current/rsvd files, limit failures incrementing `events max` or failcnt, NUMA usage output, reservation charge release on unmap/truncate, cgroup removal with active hugetlb pages, and migration preserving cgroup state.
