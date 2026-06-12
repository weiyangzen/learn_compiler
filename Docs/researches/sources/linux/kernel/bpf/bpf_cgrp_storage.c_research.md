# Research: sources/linux/kernel/bpf/bpf_cgrp_storage.c

## Purpose
`bpf_cgrp_storage.c` adapts the generic BPF local-storage engine for cgroup owners. It implements cgroup storage map operations and helper prototypes for BPF programs to get or delete storage attached to `struct cgroup`.

## Important APIs/Data Structures
- `DEFINE_BPF_STORAGE_CACHE(cgroup_cache)` provides cache index accounting for cgroup storage maps.
- `cgroup_storage_ptr()` returns the owner storage pointer `cg->bpf_cgrp_storage`.
- Lookup/update/delete wrappers: `cgroup_storage_lookup()`, `bpf_cgrp_storage_lookup_elem()`, `bpf_cgrp_storage_update_elem()`, `cgroup_storage_delete()`, and `bpf_cgrp_storage_delete_elem()`.
- Owner teardown: `bpf_cgrp_storage_free()`.
- BPF helpers: `bpf_cgrp_storage_get()` and `bpf_cgrp_storage_delete()`, with prototypes `bpf_cgrp_storage_get_proto` and `bpf_cgrp_storage_delete_proto`.
- Map ops: `cgrp_storage_map_ops`.

## Control Flow
Userspace map operations use an integer cgroup fd as the key, convert it to a cgroup with `cgroup_v1v2_get_from_fd()`, then call generic local-storage lookup/update/delete. BPF helper calls receive a cgroup pointer directly under BPF RCU context. `bpf_cgrp_storage_get()` optionally creates storage if flags request creation and the cgroup refcount is not dying. When a cgroup is freed, `bpf_cgrp_storage_free()` destroys all local storage attached to it.

## Dependencies
- Generic local storage implementation in `bpf_local_storage.c`.
- Cgroup APIs: `struct cgroup`, `cgroup_v1v2_get_from_fd()`, `cgroup_put()`, and cgroup refcount state.
- BPF BTF IDs for cgroup pointer helper arguments.
- RCU locking as asserted by helper paths.

## Integration Points
- Built when both `CONFIG_BPF_SYSCALL` and `CONFIG_CGROUPS` are enabled.
- `cgrp_storage_map_ops` plugs into BPF map type dispatch.
- Helpers are consumed by BPF program types that are allowed to access cgroup storage.

## Risks
- Creation must not occur for dying cgroups, or storage can leak or attach to an invalid owner.
- Helper paths require BPF RCU lock context.
- Userspace fd operations must balance cgroup references on all paths.

## Test/Build Signals
- Build with cgroups and BPF syscall enabled.
- Tests should cover fd lookup/update/delete, helper get/delete with null cgroup, create-on-miss, dying cgroup rejection, owner teardown, BTF key/value validation inherited from local storage, and unsupported next-key.
