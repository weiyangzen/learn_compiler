# Research: sources/linux/security/apparmor/apparmorfs.c

## Purpose

`apparmorfs.c` implements AppArmor's securityfs and internal apparmorfs interfaces. It provides policy load/replace/remove files, policy revision notifications, permission/data query transactions, feature discovery, profile and namespace directory trees, raw binary policy export, and the dynamic `policy` symlink that redirects to the caller's namespace view.

## Important APIs and Data Structures

- Filesystem setup uses `aafs_ops`, `aafs_super_ops`, `aa_create_aafs()`, `aa_destroy_aafs()`, `aafs_create*()`, and `aafs_remove()`.
- Policy management paths include `policy_update()`, `profile_load()`, `profile_replace()`, `profile_remove()`, and `aa_simple_write_to_buffer()`.
- Revision notification uses `struct aa_revision`, `ns_revision_open/read/poll/release()`, and `__aa_bump_ns_revision()`.
- Query support uses `query_label()`, `query_data()`, `struct multi_transaction`, `aa_write_access()`, and `aa_sfs_access`.
- Dynamic policy tree functions include `__aafs_profile_mkdir()`, `__aafs_profile_rmdir()`, `__aafs_profile_migrate_dents()`, `__aafs_ns_mkdir()`, and `__aafs_ns_rmdir()`.
- Optional raw-data export uses `struct rawdata_f_data`, `__aa_fs_create_rawdata()`, `__aa_fs_remove_rawdata()`, `rawdata_open/read/release()`, and zstd decompression.
- Feature reporting is described by nested `struct aa_sfs_entry` arrays.

## Control Flow

At initialization, `aa_create_aafs()` mounts anonymous apparmorfs, creates the static `securityfs` AppArmor tree, creates root policy operation files, builds the internal `.policy` namespace tree, installs the magic `policy` symlink, and creates `.null`. Policy writes copy a complete user buffer from offset 0, check `aa_may_manage_policy()`, then call profile replacement/removal helpers. Query writes allocate a transaction page, parse a command prefix, compute permissions or data blocks, and later reads return the stored transaction result.

Dynamic namespace/profile creation mirrors loaded policy into apparmorfs directories while holding namespace locks. Profile files expose name, mode, attachment, hash, and optional raw-policy symlinks. The `profiles` seq file performs depth-first traversal across namespace/profile trees with nested locking.

## Dependencies

The file depends on securityfs, VFS/simplefs helpers, anonymous mounts, fs_context, seq_file, poll/wait queues, copy_from_user, zstd, AppArmor policy namespaces, labels, audit, policy unpack/load data, resources, IPC, task context, and crypto hash helpers. Optional raw export depends on `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY`.

## Integration Points

This is AppArmor's main userspace ABI under `/sys/kernel/security/apparmor`. Policy tools use `.load`, `.replace`, `.remove`, `revision`, `.access`, `profiles`, `features`, and `policy/`. Other AppArmor files call into it to create/remove namespace, profile, and rawdata dentries as policy changes.

## Risks

This file is ABI-heavy: filenames, permissions, query formats, feature masks, and revision semantics must stay compatible with userspace policy tools. Locking order between inode locks, namespace locks, and filesystem pinning is delicate. Raw-data decompression must validate sizes and handle compression-disabled data. Dentry refcounts and `i_private` common references must remain balanced to avoid use-after-free or leaks.

## Test and Build Signals

Signals include successful boot creation of AppArmor securityfs, visible feature files, functioning policy load/replace/remove, polling `revision`, `.access` label/data queries, profile tree updates after policy replacement, raw data export when configured, and clean teardown on init failure. LTP/AppArmor policy-loader tests and lockdep are relevant.
