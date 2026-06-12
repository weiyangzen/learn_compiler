# Research: sources/linux/kernel/bpf/inode.c

## Purpose

`inode.c` implements bpffs, the minimal filesystem used by `bpf(2)` object pinning. It provides inode creation, object pin/get operations for BPF programs, maps, and links, debug read support for maps that can render elements through seq_file, mount option parsing, filesystem registration, and optional preload population of bpffs iterator links.

The file is the bridge between VFS paths and live BPF kernel objects. It owns reference transitions from file descriptors to pinned dentries, from pinned inodes back to new file descriptors, and from inode destruction back to object put operations.

## Important APIs and Data Structures

- `enum bpf_type` distinguishes pinned program, map, and link objects.
- `bpf_any_get()` and `bpf_any_put()` abstract reference increments/decrements for `struct bpf_prog`, `struct bpf_map`, and `struct bpf_link`.
- `bpf_fd_probe_obj()` probes a user fd as map, program, then link and returns the object plus type.
- `bpf_get_inode()` creates allowed bpffs inodes for directories, regular files, and symlinks.
- Empty inode operation tables `bpf_prog_iops`, `bpf_map_iops`, and `bpf_link_iops` identify the object type stored in `inode->i_private`.
- `struct map_iter` and `bpffs_map_seq_ops` support `cat`-style debug reads of maps with `map_seq_show_elem`.
- `bpffs_map_fops`, `bpffs_obj_fops`, and `bpf_iter_fops` determine how pinned objects behave when opened.
- Public object APIs include `bpf_obj_pin_user()`, `bpf_obj_get_user()`, and exported `bpf_prog_get_type_path()`.
- Mount option support uses `struct bpf_mount_opts`, `struct bpffs_btf_enums`, `bpf_fs_parameters`, `bpf_parse_param()`, and `bpf_show_options()`.
- Filesystem setup uses `bpf_context_ops`, `bpf_fs_type`, `bpf_fill_super()`, `bpf_get_tree()`, `bpf_kill_super()`, and `bpf_init()`.

## Control Flow

Pinning starts in `bpf_obj_pin_user()`. The function probes the supplied fd with `bpf_fd_probe_obj()`, which obtains a reference to a map, program, or link. It then calls `bpf_obj_do_pin()`, which creates a user path, verifies the parent inode is a bpffs directory, passes the VFS security mknod hook, and creates a typed object inode through `vfs_mkobj()`. If creation fails, the object reference is dropped.

Object lookup starts in `bpf_obj_get_user()`. It converts BPF open flags to file flags, resolves the path with `user_path_at()`, checks path permissions, identifies the inode type through the marker iops table, increments the underlying BPF object reference, touches atime, and wraps the object into a new fd. Link gets require `O_RDWR`.

Map debug reads are seq_file based. `bpffs_map_open()` allocates a `map_iter` with a key buffer sized to the map key. Iteration starts with `SEQ_START_TOKEN`, then repeatedly calls `map->ops->map_get_next_key()` under RCU. `map_seq_show()` emits a warning header or calls `map_seq_show_elem()`. Release frees the key and iterator.

Directory operations are simple VFS operations with bpffs-specific policy. `bpf_lookup()` rejects dotted names in permission-bearing directories so future special files can use dotted names. `bpf_mkdir()` creates bpffs directories with `simple_dir_operations`, and `bpf_symlink()` allocates a link target string and installs simple symlink operations.

Mount option parsing handles uid, gid, mode, and delegation masks. Delegation options can be symbolic names resolved through vmlinux BTF enums or numeric masks. Nonexistent options are historically ignored. Nonzero delegation masks require `CAP_SYS_ADMIN`. `bpf_show_options()` reconstructs mount options for `/proc/mounts`, preferring enum names when BTF lookup succeeds.

Superblock creation in `bpf_fill_super()` verifies user namespace privilege rules, creates the simple root, applies uid/gid/mode, sets bpffs root directory operations, calls `populate_bpffs()`, then restores sticky bit and requested permissions. Preload population serializes with `bpf_preload_lock`, loads or references `bpf_preload`, asks it for iterator links, and pins those links into the root.

Filesystem registration runs from `bpf_init()` at `fs_initcall`, creating `/sys/fs/bpf` as a sysfs mount point and registering the `bpf` filesystem type.

## Dependencies

The file depends on VFS and fs_context APIs, simplefs helpers, path creation helpers, inode ownership/idmapping helpers, LSM hooks (`security_path_mknod`, `security_bpf_prog`), BPF program/map/link reference APIs, BPF iterator file operations, BTF enum lookup, and the optional `bpf_preload` module interface. It also depends on current uid/gid and current umask state for mount and object mode defaults.

## Integration Points

- `BPF_OBJ_PIN` style operations integrate through `bpf_obj_pin_user()`.
- `BPF_OBJ_GET` style operations integrate through `bpf_obj_get_user()`.
- Kernel users that need a typed program by path integrate through exported `bpf_prog_get_type_path()`.
- Map implementations integrate by optionally providing `map_seq_show_elem()` and `map_get_next_key()`.
- Iterator links integrate with bpffs through `bpf_mklink()` and `bpf_iter_fops`.
- Mount delegation integrates with BPF tokens through persisted mount masks for commands, map types, program types, and attach types.
- Preload integrates through exported `bpf_preload_ops` and root-directory link pinning.

## Risks

- Reference management must remain exact. Pin failure paths drop acquired references, object get failure paths drop newly acquired references, and inode destruction drops the object stored in `i_private`.
- Inode type identification depends on exact iops pointer identity. Any future operation-table changes must preserve this type marker behavior or update `bpf_inode_type()`.
- The map seq_file interface is explicitly debug-only and format-unstable. Consumers should not treat it as ABI.
- Mount delegation parsing accepts symbolic and numeric forms. Incorrect BTF enum matching or mask handling could expose broader delegation than intended.
- Preload population happens while root permissions are temporarily cleared and later restored; error paths and locking must preserve consistent root state.
- Dotted-name rejection is conditional on directory permission bits and is meant to reserve special names. Policy changes here affect userspace-visible bpffs namespace behavior.

## Test and Build Signals

- Build coverage should include configurations with and without preload module support, BTF availability, user namespace mounts, and iterator links.
- Runtime smoke signals include successful registration of the `bpf` filesystem and `/sys/fs/bpf` mount point creation.
- Behavioral tests should pin and get maps, programs, and links; verify reference cleanup on failed pin/get paths; verify link `O_RDWR` requirements; read seq-enabled maps through bpffs; parse and print uid/gid/mode/delegation mount options; reject invalid uid/gid mappings; reject dotted names where expected; and verify symlink and directory operations.
- Security test signals include LSM mknod and BPF program checks, capability enforcement for delegation options, and user namespace mount privilege checks.
