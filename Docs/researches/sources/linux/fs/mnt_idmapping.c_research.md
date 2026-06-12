# Research: sources/linux/fs/mnt_idmapping.c

## Purpose

This file implements mount idmapping support: conversion between filesystem kernel ids and VFS ids, allocation and lifetime management for per-mount idmaps, and reporting mount idmaps through seq-file output. It is central to idmapped mounts and permission checks that must interpret inode ownership through a mount-specific mapping.

## Important APIs and Data Structures

- `struct mnt_idmap` stores uid and gid maps plus a refcount.
- `nop_mnt_idmap` is the identity mapping exported to callers that do not use idmapped mounts.
- `invalid_mnt_idmap` maps all ids to invalid VFS ids and is also exported.
- `make_vfsuid()` and `make_vfsgid()` map filesystem `kuid_t` and `kgid_t` values into mount-relative `vfsuid_t` and `vfsgid_t`.
- `from_vfsuid()` and `from_vfsgid()` map VFS ids back into filesystem kernel ids for inode updates.
- `vfsgid_in_group_p()` checks whether a VFS gid belongs to the caller's groups.
- `alloc_mnt_idmap()`, `mnt_idmap_get()`, and `mnt_idmap_put()` manage allocated idmap lifetime.
- `statmount_mnt_idmap()` emits uid or gid mapping records relative to the caller's user namespace.

## Control Flow

Mapping from inode ids to VFS ids first handles sentinel mappings. The identity idmap returns the original kernel id wrapped as a VFS id, and the invalid idmap returns an invalid VFS id. Otherwise, the code converts from the filesystem user namespace to a raw numeric id, using direct extraction for the initial namespace or `from_kuid()`/`from_kgid()` for non-initial namespaces. That raw id is then mapped down through the mount idmap's uid or gid map.

Mapping from VFS ids back to inode ids follows the reverse path: handle sentinels, map up through the mount idmap, then either construct an initial-namespace kernel id or call `make_kuid()`/`make_kgid()` for a non-initial filesystem namespace.

Allocation copies a user namespace's uid and gid maps into a private `struct mnt_idmap`. `copy_mnt_idmap()` handles compact inline maps by structure copy and larger maps by duplicating forward and reverse extent arrays. Refcount operations skip the global sentinel maps, and final put frees any dynamically allocated extent arrays.

`statmount_mnt_idmap()` selects the uid or gid map, resolves each lower range into the caller's current user namespace, skips unresolvable ranges, and writes NUL-separated records to the seq file while detecting overflow.

## Dependencies

This file depends on credential, filesystem, mount-idmapping, slab, user-namespace, and seq-file APIs. It uses id-map primitives such as `map_id_down()`, `map_id_up()`, `map_id_range_up()`, `from_kuid()`, `from_kgid()`, `make_kuid()`, and `make_kgid()`.

## Integration Points

- Permission logic in `fs/namei.c` consumes mount idmaps through helpers such as `i_uid_into_vfsuid()`, `i_gid_into_vfsgid()`, and `vfsgid_in_group_p()`.
- Filesystems that implement idmapped operations receive `struct mnt_idmap *` through VFS inode-operation callbacks.
- `nop_mnt_idmap` is used by filesystems, including Minix in this work item, when ownership should be interpreted without mount remapping.
- Mount/stat reporting calls `statmount_mnt_idmap()` to expose mappings to userspace.

## Risks

- Idmapping affects permission checks and inode ownership writeback, so invalid or missing mappings must return invalid ids rather than silently wrapping.
- `copy_mnt_idmap()` depends on user namespace maps being immutable after publication and uses memory barriers around `nr_extents`; incorrect ordering could copy inconsistent maps.
- Large extent maps allocate two arrays; partial allocation failure must free the first array.
- Sentinel idmaps are global objects with fixed refcounts and must never be freed.
- `statmount_mnt_idmap()` intentionally skips ranges the caller cannot resolve, which can make output partial by design.

## Test and Build Signals

- Build requires idmapped mount and user namespace types to match the exported symbols used elsewhere in VFS.
- Unit or integration tests should cover identity mapping, invalid mapping, non-initial filesystem namespaces, unmapped ids, and round-trip mapping where possible.
- Refcount tests should allocate and drop idmaps with inline and heap-backed extent arrays.
- Statmount tests should verify seq output, overflow handling, and caller-namespace-relative lower-id translation.
