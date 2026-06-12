# Research: sources/linux/kernel/user_namespace.c

## Purpose

`user_namespace.c` implements user namespace creation, teardown, ID mapping, `/proc` map read/write operations, setgroups policy, and proc namespace operations.

## Important APIs/Data Structures

- `create_user_ns()`, `unshare_userns()`, `__put_user_ns()`, and `free_user_ns()` manage namespace lifetime.
- ID conversion APIs include `make_kuid()`, `from_kuid()`, `from_kuid_munged()`, `make_kgid()`, `from_kgid()`, project ID equivalents, and range mapping helpers.
- `map_write()`, `proc_uid_map_write()`, `proc_gid_map_write()`, `proc_projid_map_write()`, `proc_setgroups_write()`, and seq operations implement procfs interfaces.
- `struct uid_gid_map` uses inline extents for small maps and sorted forward/reverse arrays for larger maps.
- `userns_operations` connects user namespaces to the proc namespace API.

## Control Flow

Namespace creation checks depth, increments hierarchical user namespace counts, rejects chrooted creators and unmapped owner/group IDs, runs security hooks, allocates a namespace, initializes rlimits and flags, registers sysctls, installs full capabilities in the new credential, and adds the namespace to the namespace tree. Teardown is workqueue-based and walks parent references, freeing large ID maps, sysctls, keys, namespace common state, and ucounts.

ID map writes accept one page-sized write at offset zero, parse non-overlapping extents, check capabilities and root-mapping restrictions, translate lower IDs through the parent map, sort large maps, publish extents with a write barrier, and reject subsequent writes. Mapping lookups use linear search for base extents and binary search for sorted large maps.

## Dependencies

The file depends on credentials, capabilities, security hooks, procfs seq files, user access, sorting/bsearch, sysctls through ucounts, namespace tree/common helpers, keyrings, and binfmt misc.

## Integration Points

Credential copy/unshare calls create namespaces here. Procfs map files use the seq/write operations. Other subsystems call exported ID conversion helpers. Namespace installation uses `nsset` and proc namespace operations.

## Risks

ID map publication relies on one-time writes and memory barriers. Root UID mappings require CAP_SETFCAP checks to avoid unsafe file capability creation. Setgroups policy is irreversible in the deny direction after gid-map constraints. Large-map allocation and sorting must clean up both forward and reverse arrays on errors. In this snapshot there are visible duplicated tokens in `cmp_map_id()`/`uid_m_show()`, which are build-review signals.

## Test/Build Signals

Build with keyring, binfmt misc, and proc namespace combinations. Runtime tests should cover nested namespace depth, unmapped owner/group rejection, uid/gid/projid map writes, large extent maps, setgroups allow/deny ordering, namespace install permission checks, and ID conversion fallbacks to overflow values.
