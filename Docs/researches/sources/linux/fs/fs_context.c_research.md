# Research: sources/linux/fs/fs_context.c

## Purpose
This file implements allocation, parsing, duplication, logging, cleanup, and disposal of `struct fs_context`, the VFS object used to configure mounts, submounts, and superblock reconfiguration before the actual mount operation completes.

## Important APIs/Data Structures
Important APIs include `vfs_parse_fs_param_source()`, `vfs_parse_fs_param()`, `vfs_parse_fs_qstr()`, `vfs_parse_monolithic_sep()`, `generic_parse_monolithic()`, `fs_context_for_mount()`, `fs_context_for_reconfigure()`, `fs_context_for_submount()`, `vfs_dup_fs_context()`, `logfc()`, `put_fs_context()`, `parse_monolithic_mount_data()`, `vfs_clean_context()`, and `finish_clean_context()`. Core structures are `struct fs_context` and `struct fc_log`.

## Control Flow
Parsing first handles common superblock flags such as `ro`, `rw`, `sync`, `async`, `lazytime`, and `nolazytime`. Parameters then pass through LSM parsing, filesystem-specific `parse_param`, and finally default `source` handling. Monolithic data is split into key/value strings after security options are consumed.

Context allocation is centralized in `alloc_fs_context()`: it fills purpose, flags, filesystem type reference, credentials, network namespace, log prefix, and user namespace based on mount/submount/reconfigure purpose, then calls the filesystem `init_fs_context()`. Disposal reverses that state and calls filesystem `free()` only after successful initialization.

## Dependencies
Dependencies include filesystem type registration refs, fs parser helpers, security hooks, namespace references, mount internals, superblock active references, slab allocation, and printk-style logging.

## Integration Points
Mount code obtains contexts for mount and reconfigure operations. Filesystems plug in through `init_fs_context`, `parse_param`, `parse_monolithic`, `dup`, and `free`. LSMs integrate through fs-context security parsing, duplication, submount inheritance, and cleanup.

## Risks
Risks include leaking references on partially initialized contexts, double-freeing filesystem-private data, accepting duplicated `source`, losing LSM options during monolithic parsing, and reusing a context after a successful operation before it is reinitialized. `need_free`, phase transitions, and split cleanup/reinit handle those cases.

## Test/Build Signals
Build signals include exported context helpers and parser helpers. Runtime signals include `invalf()` messages for malformed parameters, `-ENOPARAM` handoff among parsers, `-EOPNOTSUPP` when duplication is unsupported, and context phase changes around `FS_CONTEXT_AWAITING_RECONF`.
