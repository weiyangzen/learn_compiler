# Research: sources/linux/fs/vboxsf/super.c

## Purpose
`super.c` implements vboxsf filesystem registration, mount context parsing, superblock creation, module setup/teardown, inode cache allocation, and statfs. It connects the VFS filesystem type to the VirtualBox guest HGCM service and maps a named host shared folder into a Linux superblock.

## Important APIs/data structures
Important objects include `vboxsf_fs_type`, `vboxsf_context_ops`, `vboxsf_super_ops`, `vboxsf_inode_cachep`, `struct vboxsf_fs_context`, and `struct vboxsf_sbi`. Mount parameters include `nls`, `uid`, `gid`, `ttl`, `dmode`, `fmode`, `dmask`, and `fmask`. The module parameter `follow_symlinks` controls whether the host resolves symlinks or exposes them to the guest.

## Control flow
Module init registers the filesystem. On mount, `vboxsf_init_fs_context()` allocates context state, option parsing updates it, and `vboxsf_get_tree()` ensures one-time driver setup before calling `get_tree_nodev()`. `vboxsf_setup()` creates the inode cache, connects to the VirtualBox guest device, selects UTF-8 protocol mode, and optionally requests symlink exposure. `vboxsf_fill_super()` allocates `sbi`, loads NLS if needed, creates a backing-dev name, maps the host folder, stats the root, initializes the root inode, and sets `sb->s_root`. Unmount unmaps the folder, frees IDs/NLS/IDR state, and module exit disconnects and destroys caches after unregistering.

## Dependencies
The file depends on fs context parsing, IDA/IDR allocation, NLS, backing device setup, VirtualBox guest wrappers, VFS superblock/inode APIs, and the protocol definitions in `shfl_hostintf.h`. It depends on `CONFIG_VBOXSF_FS` build composition for operation tables defined in other source files.

## Integration points
`utils.c` is used to initialize root and later inodes. `vboxsf_wrappers.c` supplies connect, map, stat, fsinfo, UTF-8, symlink, and unmap operations. The VFS enters via filesystem registration and `mount -t vboxsf <share> <mountpoint>`. Reconfigure updates options and reapplies root inode attributes.

## Risks
Mount setup has many staged resources, so failure labels must free NLS tables, IDA IDs, IDRs, mapped folders, and allocated superblock info correctly. Old binary mount data is explicitly rejected. Shared setup is protected by a mutex; teardown must respect delayed RCU inode freeing before cache destruction. The root dentry is created before `sb->s_fs_info` is assigned, making ordering assumptions around inode free paths important on failures.

## Test/build signals
Tests should cover successful mount/unmount, invalid or old binary mount data, NLS loading failures, option parsing/reconfigure, statfs, symlink mode with and without host support, and host folder rejection. Build signals include module load/unload and built-in registration paths.
