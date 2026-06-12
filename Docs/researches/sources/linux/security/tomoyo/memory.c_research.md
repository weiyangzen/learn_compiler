# Research: sources/linux/security/tomoyo/memory.c

## Purpose
`memory.c` manages TOMOYO policy memory accounting, interned name storage, group header allocation, and initial kernel namespace/domain setup. It provides shared allocation helpers used by policy update paths and maintains memory quotas visible through TOMOYO statistics.

## Important APIs and Data Structures
- `tomoyo_memory_used[]` and `tomoyo_memory_quota[]` track policy, audit, and query memory classes.
- `tomoyo_warn_oom()` emits per-process OOM warnings and panics if policy initialization fails before policy load completes.
- `tomoyo_memory_ok()` accounts a newly allocated object against policy memory quota.
- `tomoyo_commit_ok()` allocates, accounts, copies a stack-prepared entry into permanent memory, and clears the source on success.
- `tomoyo_get_group()` gets or creates a `struct tomoyo_group` in a namespace/type group list and increments its users count.
- `tomoyo_name_list[TOMOYO_MAX_HASH]` stores interned `struct tomoyo_name` entries.
- `tomoyo_get_name()` interns strings as `struct tomoyo_path_info` and reference-counts existing entries.
- `tomoyo_kernel_namespace` is the initial namespace; `tomoyo_mm_init()` initializes name lists, namespace state, and the kernel domain.

## Control Flow
- Policy writers prepare stack-local entries, obtain referenced names/groups/conditions, and call `tomoyo_commit_ok()` through generic update helpers to install permanent copies.
- `tomoyo_memory_ok()` is called after allocation while `tomoyo_policy_lock` is held. It increments policy memory, checks quota, and rolls back on quota failure.
- `tomoyo_get_name()` hashes the string, scans the bucket for a non-GC matching entry, increments its users count, or allocates a combined header/string object and fills path metadata.
- `tomoyo_get_group()` parses a group name from policy text, interns it, locks policy, searches the namespace group list, increments existing users count, or creates a new group with an initialized member list.
- `tomoyo_mm_init()` prepares global name buckets, sets `<kernel>` namespace/domain metadata, and inserts the kernel domain into `tomoyo_domain_list`.

## Dependencies
- Depends on `common.h` for namespace/domain/group/name structures, memory stat indexes, policy lock, domain list, and path metadata filling.
- Uses kernel hash, slab allocation, `ksize()`, mutexes, atomics, and list APIs.
- GC in `gc.c` decrements memory accounting via actual frees; this file only increments/allocates.

## Integration Points
- All policy update modules depend on `tomoyo_get_name()` and `tomoyo_commit_ok()` for stable policy storage.
- `group.c` depends on `tomoyo_get_group()` before adding members.
- `common.c` exposes quota and usage through the `stat` interface and built-in policy loading depends on initialized memory structures.
- `domain.c` relies on `tomoyo_kernel_domain` and `tomoyo_kernel_namespace` initialized here.

## Risks
- Memory accounting uses `ksize()`, not requested allocation size. Quotas must account for allocator rounding.
- `tomoyo_commit_ok()` clears the source object after copying; callers must not assume stack-local embedded references remain available except for explicit cleanup paths.
- `tomoyo_get_name()` stores strings permanently until refcount reaches zero and GC runs; missed `tomoyo_put_name()` calls leak policy memory.
- `tomoyo_warn_oom()` panics before policy load to avoid running with partial MAC initialization.

## Test and Build Signals
- Initialization tests should verify `<kernel>` namespace and domain exist, name buckets are initialized, and kernel domain has an ACL list.
- Quota tests should set policy memory quotas through `stat`, add policy until quota is exceeded, and verify OOM warnings and failed updates.
- Refcount/GC tests should add/delete repeated names and groups and confirm memory usage eventually drops after GC.
