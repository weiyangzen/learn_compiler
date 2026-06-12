# Research: sources/linux/mm/hugetlb_sysctl.c

## Purpose
`hugetlb_sysctl.c` registers `/proc/sys/vm` controls for default HugeTLB pool sizing, mempolicy-aware sizing, shared-memory group permission, overcommit limits, and optional gigantic-page migration control.

## Important APIs/data structures
- `movable_gigantic_pages` is exported as a sysctl when hugepage migration support is enabled.
- `proc_hugetlb_doulongvec_minmax()` duplicates a ctl table and redirects data to a temporary variable before invoking `proc_doulongvec_minmax()`.
- `hugetlb_sysctl_handler_common()` reads or writes the default hstate's `nr_hugepages`, optionally obeying current mempolicy.
- `hugetlb_overcommit_handler()` reads or writes `default_hstate.nr_overcommit_huge_pages`.
- `hugetlb_table[]` defines `nr_hugepages`, optional `nr_hugepages_mempolicy`, `hugetlb_shm_group`, `nr_overcommit_hugepages`, and optional `movable_gigantic_pages`.
- `hugetlb_sysctl_init()` registers the table under `vm`.

## Control flow
Read/write handlers first reject unsupported HugeTLB systems. Pool-size writes parse into a temporary `unsigned long` and call `__nr_hugepages_store_common()` for the actual resize. Overcommit writes reject unsupported runtime gigantic pages, parse a temporary value, then update the hstate overcommit counter under `hugetlb_lock`. The duplicated table avoids races from mutating the shared ctl table data pointer during parsing.

## Dependencies
The file depends on sysctl support, `hugetlb_internal.h`, `default_hstate`, HugeTLB support checks, `hugetlb_lock`, `sysctl_hugetlb_shm_group`, NUMA configuration for mempolicy-aware sizing, and `CONFIG_ARCH_ENABLE_HUGEPAGE_MIGRATION` for the migration knob.

## Integration points
`hugetlb_init()` calls `hugetlb_sysctl_init()` after hstates are initialized. The sizing handlers delegate to the same common helper used by sysfs, so proc and sysfs resizing share lock and allocation behavior implemented in `hugetlb.c`.

## Risks
These proc knobs operate only on the default hstate, unlike sysfs which exposes every hstate. Writes may fail with `-EOPNOTSUPP` when HugeTLB is unavailable or `-EINVAL` for unsupported runtime gigantic resizing/overcommit. Handler data is intentionally temporary; future additions should preserve that pattern to avoid sysctl table races.

## Test/build signals
Build coverage depends on `CONFIG_SYSCTL`, `CONFIG_NUMA`, and `CONFIG_ARCH_ENABLE_HUGEPAGE_MIGRATION`. Runtime signals include `/proc/sys/vm/nr_hugepages` resizing the default pool, `nr_hugepages_mempolicy` honoring mempolicy on NUMA builds, `nr_overcommit_hugepages` updates under lock, `hugetlb_shm_group` read/write behavior, and absence of these controls when sysctl support is disabled.
