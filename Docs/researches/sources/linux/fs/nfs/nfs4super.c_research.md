# Research: sources/linux/fs/nfs/nfs4super.c

## Purpose

`nfs4super.c` provides NFSv4 superblock operations, NFSv4 subversion registration, mount/referral tree construction, referral loop protection, inode eviction cleanup, and module init/exit wiring for the NFSv4 client.

## Important APIs and Data Structures

- `nfs4_sops` is the `struct super_operations` table for NFSv4, combining common NFS inode/stat/show operations with NFSv4-specific writeback and eviction.
- `struct nfs_subversion nfs_v4` registers NFSv4 with the common NFS client layer, including filesystem type, RPC version, client operations, super operations, and xattr handlers.
- `nfs4_write_inode()` wraps `nfs_write_inode()` and then commits pNFS layouts with `pnfs_layoutcommit_inode()`.
- `nfs4_evict_inode()` frees NFSv4 delegation, pNFS layout, generic inode, and xattr-cache state.
- `struct nfs_referral_count` tracks nested referral traversal per task.
- `nfs4_try_get_tree()` creates the mount tree for ordinary NFSv4 mounts.
- `nfs4_get_referral_tree()` creates the mount tree while following referrals.
- `init_nfs_v4()` and `exit_nfs_v4()` initialize and tear down NFSv4 module resources.

## Control Flow

Normal and referral mounts both call `do_nfs4_mount()`. That helper receives an already-created `nfs_server`, duplicates the filesystem context, makes the duplicate internal, installs the server on it, preserves the fscache uniqueness option when present, constructs a root source string for IPv4 or bracketed IPv6 hosts, mounts the server root, then uses `mount_subtree()` to walk to the requested export path. Referral recursion is bounded by a per-task counter with `NFS_MAX_NESTED_REFERRALS`.

Inode writeback first performs common NFS writeback. If that succeeds, it sends any required pNFS layoutcommit, with sync behavior derived from `writeback_control::sync_mode`.

Eviction truncates page cache, clears the inode, returns any delegation, returns and destroys pNFS layout state, clears generic NFS inode state, and zaps the NFSv4 xattr cache.

Module initialization starts DNS resolver support, idmapping, optional v4.2 xattr cache, sysctl registration, optional server-side-copy operation registration, and finally `register_nfs_version(&nfs_v4)`. Exit reverses those steps and also unloads pNFS v3 data-server connect support.

## Dependencies

This file depends on Linux VFS mount APIs, filesystem contexts, superblock operations, module init/exit, NFS common internals, NFSv4 idmapping, DNS resolution, delegation handling, pNFS, NFSv4 xattrs, and optional NFSv4.2 server-side-copy support.

## Integration Points

`nfs_v4` is the registration object that exposes this NFSv4 implementation to the shared NFS mount layer. `nfs4_register_sysctl()` and `nfs4_unregister_sysctl()` are defined in `nfs4sysctl.c`. Delegation and pNFS cleanup integrate with state and layout code. Mount creation depends on `nfs4_create_server()` or `nfs4_create_referral_server()` from the wider NFSv4 client implementation.

## Risks

- `do_nfs4_mount()` owns multiple resources (`server`, duplicated context, source string, root mount, subtree dentry); each error branch must preserve ownership rules to avoid leaks.
- Referral loop protection is per current task and capped at two nested referrals; changes to referral traversal need to preserve balanced protect/unprotect calls.
- Eviction order matters because delegation return can trigger pNFS return-on-close behavior before final layout destruction.
- Init/exit ordering must remain symmetric, especially around optional `CONFIG_NFS_V4_2` resources.

## Test and Build Signals

Build signals include NFSv4 module compilation with and without `CONFIG_NFS_V4_2`. Runtime signals include ordinary NFSv4 mounts, IPv6 source formatting, referral traversal with loop rejection, pNFS layoutcommit during writeback, delegation/layout cleanup on inode eviction, sysctl registration under `fs/nfs`, and clean module unload.
