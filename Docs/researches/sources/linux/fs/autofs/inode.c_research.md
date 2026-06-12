# Research: sources/linux/fs/autofs/inode.c

## Purpose
This file owns autofs superblock setup, mount option parsing, autofs private inode allocation, and VFS inode construction. It converts fs_context parameters into `autofs_sb_info` state and builds the anonymous autofs root.

## Important APIs/Data Structures
Important APIs include `autofs_new_ino`, `autofs_clean_ino`, `autofs_free_ino`, `autofs_kill_sb`, `autofs_init_fs_context`, and `autofs_get_inode`. The main structures are `struct autofs_sb_info`, `struct autofs_info`, `struct autofs_fs_context`, `struct fs_parameter_spec autofs_param_specs`, and `autofs_sops`.

## Control Flow
Mount setup allocates a per-mount context and `autofs_sb_info`, parses options such as `fd`, `uid`, `gid`, protocol bounds, mount type, and expire flags, validates protocol compatibility, then calls `get_tree_nodev`. `autofs_fill_super` initializes superblock operations, dentry operations, root private `autofs_info`, root inode, root dentry, owner process group, and trigger flags. Inode creation assigns directory or symlink operations based on mode.

## Dependencies
It depends on VFS fs_context parsing, file descriptor handling for the daemon pipe, pid references, autofs pipe validation helpers, simple inode/statfs helpers, RCU frees, and autofs operations from `root.c` and `symlink.c`.

## Integration Points
`init.c` exposes `autofs_init_fs_context` and `autofs_param_specs` through `autofs_fs_type`. `root.c` consumes inode operations, root file operations, and dentry operations assigned here. `waitq.c` uses the pipe and process group populated by mount parsing.

## Risks
Resource ownership around `param->file`, `sbi->pipe`, root `autofs_info`, and failed `d_make_root` paths is sensitive. Protocol negotiation must keep daemon and kernel packet formats aligned. Incorrect type parsing changes whether paths act as direct, indirect, or offset triggers.

## Test/Build Signals
Build signals include references to `autofs_root_operations`, `autofs_dir_inode_operations`, `autofs_symlink_inode_operations`, and pipe helpers. Runtime signals include mount option round-tripping via `show_options`, rejection of missing `fd`, correct protocol version reporting, and clean shutdown through `autofs_kill_sb`.
