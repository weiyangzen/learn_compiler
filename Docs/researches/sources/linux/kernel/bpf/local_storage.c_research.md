# Research: sources/linux/kernel/bpf/local_storage.c

## Purpose

`local_storage.c` implements cgroup BPF local storage map support when `CONFIG_CGROUP_BPF` is enabled. It provides map operations for shared and per-CPU cgroup storage, manages storage objects linked to cgroups and maps, validates BTF key shape, and exposes allocation/link/unlink helpers used when BPF programs attach to cgroups.

The file is scoped to cgroup storage rather than all BPF local storage types. It stores cgroup storage entries in both an rbtree for lookup by key and lists for map-wide and cgroup-wide lifetime management.

## Important APIs and Data Structures

- `struct bpf_cgroup_storage_map` embeds `struct bpf_map` and adds a spinlock, rb root, and map-wide storage list.
- `map_to_storage()` converts from generic map pointer to cgroup storage map.
- `attach_type_isolated()` distinguishes keys that include attach type (`struct bpf_cgroup_storage_key`) from legacy/simple `u64` cgroup inode keys.
- `bpf_cgroup_storage_key_cmp()` orders keys for the rbtree.
- Lookup and insertion helpers: `cgroup_storage_lookup()` and `cgroup_storage_insert()`.
- Map operations:
  - `cgroup_storage_map_alloc()`
  - `cgroup_storage_map_free()`
  - `cgroup_storage_lookup_elem()`
  - `cgroup_storage_update_elem()`
  - `cgroup_storage_delete_elem()`
  - `cgroup_storage_get_next_key()`
  - `cgroup_storage_check_btf()`
  - `cgroup_storage_seq_show_elem()`
  - `cgroup_storage_map_usage()`
- Per-CPU user copy/update helpers: `bpf_percpu_cgroup_storage_copy()` and `bpf_percpu_cgroup_storage_update()`.
- Program/storage binding: `bpf_cgroup_storage_assign()`.
- Storage lifetime helpers: `bpf_cgroup_storage_alloc()`, `bpf_cgroup_storage_free()`, `bpf_cgroup_storage_link()`, and `bpf_cgroup_storage_unlink()`.
- Exported map ops: `cgroup_storage_map_ops`.

## Control Flow

Map allocation validates key size, nonzero value size, maximum value size, allowed flags, access flags, and the requirement that `max_entries` is zero. Per-CPU cgroup storage additionally caps value size by `PCPU_MIN_UNIT_SIZE`. Allocation initializes the embedded map from attributes, initializes the spinlock, sets an empty rb root, and initializes the storage list.

Lookups acquire `map->lock` unless the caller declares it already locked, then walk the rb tree using `bpf_cgroup_storage_key_cmp()`. A successful lookup returns the storage object, and map lookup returns the shared storage buffer data pointer. Updates support only `BPF_F_LOCK` and `BPF_EXIST`. Locked updates use `copy_map_value_locked()` when the map value has a BPF spin lock. Normal shared updates allocate a new buffer, copy and initialize the value, atomically exchange `storage->buf`, and free the old buffer through RCU.

Per-CPU copy and update paths look up storage under RCU and the map lock, then either operate on one CPU selected through `BPF_F_CPU` or iterate all possible CPUs. Values are rounded to 8-byte strides for all-CPU user buffers to avoid leaking kernel memory from per-CPU allocation padding.

`cgroup_storage_get_next_key()` walks the map-wide list under the spinlock. With no key it returns the first entry. With a key it finds the current storage and returns the next list entry, translating back to either full cgroup-storage key or inode ID depending on key mode.

Freeing a map takes `cgroup_lock()`, unlinks and frees all storage entries, then warns if the rb root or list are not empty. Individual storage allocation chooses shared buffer or per-CPU allocation based on `cgroup_storage_type(map)`, computes memory pages, initializes map values, and records the owning storage map. Freeing uses RCU callbacks specific to shared or per-CPU storage.

`bpf_cgroup_storage_link()` fills the storage key from cgroup ID and attach type, inserts into the rb tree, links into the map list and cgroup storage list, and uses the map spinlock. `bpf_cgroup_storage_unlink()` removes the same rb node and list entries under the lock.

## Dependencies

The file depends on cgroup BPF configuration, cgroup internals, rbtrees, lists, spinlocks, RCU, BTF validation helpers, BPF map allocation/copy helpers, map value initialization, cgroup IDs, cgroup locks, and cgroup attach types. It also depends on helper functions and types declared in BPF local storage headers, including `struct bpf_cgroup_storage`, `struct bpf_storage_buffer`, and `cgroup_storage_type()`.

## Integration Points

- The BPF map subsystem integrates through `cgroup_storage_map_ops`.
- BPF program attach paths integrate through `bpf_cgroup_storage_assign()` and `bpf_cgroup_storage_alloc()`.
- Cgroup lifetime and attach/detach paths integrate through `bpf_cgroup_storage_link()`, `bpf_cgroup_storage_unlink()`, and the `cgroup->bpf.storages` list.
- bpffs map debug read integrates through `map_seq_show_elem`, implemented by `cgroup_storage_seq_show_elem()`.
- Spin-locked map values integrate with shared storage updates through `copy_map_value_locked()`.
- BTF map validation integrates through `cgroup_storage_check_btf()` for both full key and u64 key modes.

## Risks

- Lock ordering and RCU lifetime are central. Lookups use a spinlock but return storage pointers used under RCU, while shared buffer replacement uses `xchg()` and `kfree_rcu()`.
- `cgroup_storage_get_next_key()` uses list order, while lookup uses rb tree order. This is acceptable map iteration behavior but should not be mistaken for sorted traversal.
- Delete is intentionally unsupported and returns `-EINVAL`; callers must not expect userspace map delete semantics.
- The map usage report currently counts only the map wrapper and not dynamically allocated storage entries, so memory accounting may understate actual usage.
- BTF validation is structural and offset-sensitive. Any change to `struct bpf_cgroup_storage_key` layout must be reflected here.
- Per-CPU update flags combine low 32-bit update mode with high bits for CPU selection; validation bugs could write wrong CPU slots.

## Test and Build Signals

- The entire implementation is compiled only under `CONFIG_CGROUP_BPF`.
- Build depends on cgroup internals and BTF helpers being available.
- Map API tests should cover both key sizes, shared and per-CPU storage types, invalid flags, nonzero `max_entries`, value-size limits, lookup/update/no-delete semantics, get-next-key iteration, and BTF key validation.
- Lifetime tests should attach/detach programs with cgroup storage, free maps with live storage entries, and verify rb/list cleanup warnings do not trigger.
- Concurrency tests should exercise shared buffer replacement under readers, per-CPU all-CPU copy/update, and map free while cgroup storage is being unlinked through attach/detach paths.
