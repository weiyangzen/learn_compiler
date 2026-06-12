# Research: sources/linux/fs/nfs/nfs4idmap.h

## Purpose

This header exposes the NFSv4 idmapping API used by the NFS client. It keeps the interface independent with forward declarations and declares lifecycle, fattr name-management, and owner/group mapping functions implemented in `nfs4idmap.c`.

## Important APIs and Data Structures

- Forward declarations cover `struct nfs_client`, `struct nfs_server`, `struct nfs_fattr`, and `struct nfs4_string`.
- Lifecycle declarations: `nfs_idmap_init()`, `nfs_idmap_quit()`, `nfs_idmap_new()`, and `nfs_idmap_delete()`.
- Attribute-name declarations: `nfs_fattr_init_names()`, `nfs_fattr_free_names()`, and `nfs_fattr_map_and_free_names()`.
- Mapping declarations: `nfs_map_name_to_uid()`, `nfs_map_group_to_gid()`, `nfs_map_uid_to_name()`, `nfs_map_gid_to_group()`, and `nfs_map_string_to_numeric()`.
- `nfs_idmap_cache_timeout` is declared as the external key cache timeout knob.

## Control Flow

The header itself has no runtime control flow. It defines the call surface used by client lifecycle code to create/delete per-client idmap state and by attribute/procedure code to translate between wire-format NFSv4 owner/group strings and kernel IDs.

## Dependencies

The header includes `<linux/uidgid.h>` for `kuid_t` and `kgid_t`, plus `<uapi/linux/nfs_idmap.h>` for idmap message constants and structures. It avoids including full NFS client structure definitions by forward-declaring types.

## Integration Points

- Included by `nfs4client.c` for client idmap lifecycle.
- Paired directly with `nfs4idmap.c`, which implements all declared functions.
- Used by NFSv4 attribute decode/update code outside this subset to initialize, map, and free owner/group strings.

## Risks

This is a narrow interface header, so risk is mainly ABI/API drift within the kernel tree. Changing prototypes affects every NFSv4 attribute caller. Removing forward declarations or adding heavy includes could increase compile-time coupling. The timeout declaration must match the sysctl/module parameter definition elsewhere.

## Test/Build Signals

Build signals are compile-time: all NFSv4 idmap users must see consistent prototypes and type definitions. Runtime validation is indirect through the `nfs4idmap.c` mapping paths, idmap key cache behavior, and successful NFSv4 client creation/destruction.
