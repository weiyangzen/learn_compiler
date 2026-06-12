# Research: sources/linux/include/linux/fs_context.h

## Purpose
`fs_context.h` defines the VFS mount API state object used to create, submount, and reconfigure superblocks, including parameter transport and mount logging.

## Important APIs/Data Structures
`enum fs_context_purpose`, `enum fs_context_phase`, and `enum fs_value_type` describe why a context exists, its state machine phase, and parameter value type. `struct fs_parameter` carries key/value data. `struct fs_context` stores ops, mutex, filesystem type, private data, root, namespaces, credentials, log, source, security data, proposed flags, and phase bits. `struct fs_context_operations` supplies `free`, `dup`, `parse_param`, `parse_monolithic`, `get_tree`, and `reconfigure`. `struct fc_log` stores mount messages.

## Control Flow
VFS allocates a context for mount/reconfigure/submount, parses parameters, invokes `get_tree()` or `reconfigure()`, then drops the context. Logging helpers record info/warn/error/inval messages.

## Dependencies
It includes kernel, refcount, errno, security, and mutex headers, and references VFS, namespace, credential, and file-operation types.

## Integration Points
It connects new mount API syscalls, legacy mount parsing, filesystem-specific mount code, LSM option handling, superblock creation helpers, and `fscontext_fops`.

## Risks
Phase transitions and ownership bits (`need_free`, `oldapi`, `exclusive`) must remain consistent. Mis-parsed parameters can reach filesystem `get_tree()` with invalid flags or source data.

## Test/Build Signals
Mount/remount/submount tests, invalid option diagnostics, LSM mount options, bdev and nodev filesystems, and fsopen/fsmount paths exercise this contract.
