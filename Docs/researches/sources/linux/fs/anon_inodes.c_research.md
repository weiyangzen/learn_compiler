# Research: sources/linux/fs/anon_inodes.c

## Purpose
This file provides the anonymous-inode helper API used by kernel subsystems that need file descriptors or `struct file` objects without a normal filesystem inode. It maintains an internal pseudo filesystem and singleton inode for lightweight anonymous files, plus secure unique-inode creation for LSM-aware users.

## Important APIs/Data Structures
- `anon_inode_getfile()`, `anon_inode_getfile_fmode()`, and `anon_inode_getfd()` create files/fds backed by the singleton anonymous inode.
- `anon_inode_create_getfile()` and `anon_inode_create_getfd()` create a unique anonymous inode with LSM security initialization.
- `anon_inode_make_secure_inode()` allocates and initializes a secure anonymous inode.
- `anon_inode_getattr()` masks file type bits from `st_mode` for legacy userspace behavior.
- Static globals `anon_inode_mnt` and `anon_inode_inode` hold the pseudo-fs mount and singleton inode.

## Control Flow
`anon_inode_init()` mounts the `anon_inodefs` pseudo filesystem and allocates the singleton inode at fs init time. The common helper `__anon_inode_getfile()` first pins the file-operations owner module if present. It either creates a secure inode with `security_inode_init_security_anon()` or takes a reference to the singleton inode, then calls `alloc_file_pseudo()` with the requested name, flags, and file operations. The resulting file uses the inode mapping and stores caller private data in `file->private_data`.

FD helpers wrap file creation in `FD_ADD()`. Attribute operations return generic stat data with the file type masked away and reject setattr with `-EOPNOTSUPP`. Dentry names are rendered dynamically as `anon_inode:<name>` for path display.

## Dependencies
This file depends on VFS pseudo-fs helpers, anonymous inode allocation, file allocation/fd installation, module refcounting, LSM anonymous inode hooks, mount initialization, dynamic dentry names, and user-visible stat behavior.

## Integration Points
Many kernel facilities use these exports to provide event, device, VM, or subsystem file descriptors without creating visible filesystem entries. Secure variants allow subsystems such as KVM to request distinct security contexts or unique inode identity. The file operations passed by callers define the actual behavior of each anonymous file.

## Risks
Callers must provide valid file operations and manage `private_data` lifetime. The module owner is pinned before file allocation and released only on creation failure; normal release is handled through the file lifetime. Secure inode creation does not hold a reference to `context_inode`, so callers must ensure it is stable for the hook call. The singleton inode deliberately has unusual stat mode behavior for compatibility with tools such as `lsof`.

## Test/Build Signals
Build signals include `CONFIG_ANON_INODES` users linking against exported helpers and LSM hook declarations. Runtime checks should cover creating files and fds, module owner failure, secure inode creation with and without context inode, `fstat()` mode masking, dentry path formatting, and cleanup on `alloc_file_pseudo()` failure.
