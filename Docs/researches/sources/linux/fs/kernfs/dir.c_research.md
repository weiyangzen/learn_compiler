# Research: sources/linux/fs/kernfs/dir.c

## Purpose
`dir.c` implements kernfs directory hierarchy management: node naming and paths, sibling indexing, node creation/destruction, lookup, VFS directory inode/file operations, activation/deactivation, recursive removal, self-removal, rename/move, namespace-aware search, and directory iteration.

## Important APIs/Data Structures
Major exported or externally used APIs include `kernfs_name`, `kernfs_path_from_node`, `pr_cont_kernfs_name`, `pr_cont_kernfs_path`, `kernfs_get_parent`, `kernfs_get_active`, `kernfs_put_active`, `kernfs_get`, `kernfs_put`, `kernfs_node_from_dentry`, `kernfs_new_node`, `kernfs_find_and_get_node_by_id`, `kernfs_add_one`, `kernfs_find_and_get_ns`, `kernfs_walk_and_get_ns`, `kernfs_create_root`, `kernfs_destroy_root`, `kernfs_root_to_node`, `kernfs_create_dir_ns`, `kernfs_create_empty_dir`, `kernfs_activate`, `kernfs_show`, `kernfs_remove`, `kernfs_break_active_protection`, `kernfs_unbreak_active_protection`, `kernfs_remove_self`, `kernfs_remove_by_name_ns`, and `kernfs_rename_ns`.

Core structures are `struct kernfs_node`, `struct kernfs_root`, red-black sibling trees (`kn->rb` under `parent->dir.children`), root IDR (`ino_idr`) for inode/id lookup, active and base reference counters, namespace tags (`struct ns_common`), and operation tables `kernfs_dops`, `kernfs_dir_iops`, and `kernfs_dir_fops`.

## Control Flow
Path helpers compute relative paths under RCU and, when parent pointers are mutable, under `kernfs_rename_lock`. Name hashing combines namespace ID and name, reserves special hash positions for dot entries, and drives sibling rbtree order.

Creation allocates a node, assigns an ID through the root IDR, initializes attributes and security, links to the parent, inserts into the parent rbtree with `kernfs_link_sibling`, updates parent revision/timestamps, and activates the subtree unless the root requests deactivated creation. Lookup takes `kernfs_rwsem`, applies namespace filtering, finds a child in the rbtree, rejects inactive nodes, obtains an inode, and splices it into the dentry.

Removal marks the subtree `KERNFS_REMOVING`, deactivates nodes by biasing active refs, drains active users and open files, unlinks each leftmost descendant, clears inode nlinks across mounted superblocks, updates parent timestamps, and drops base references. `kernfs_remove_self` handles deletion from inside an active kernfs operation by breaking active protection and arbitrating concurrent self-removers with `KERNFS_SUICIDAL` and `KERNFS_SUICIDED`.

Rename validates active state, invariant-parent rules, and destination uniqueness, duplicates a new name if needed, unlinks from the old sibling tree, updates parent/name/ns under rename protection where needed, recomputes hash, and relinks. Readdir tracks position by hash, skips inactive or wrong-namespace nodes, emits entries, and pins the current node in `file->private_data`.

## Dependencies
This file depends on Linux VFS, dcache, rbtree, IDR, RCU, rwsem, waitqueue, namespace, security, and slab primitives. It includes `kernfs-internal.h` for internal types, operation declarations, inode helpers, mount/superblock state, file draining, xattrs, and attribute helpers.

## Integration Points
The inode and file operation tables are used by kernfs inode creation code in sibling objects from the same Makefile. Syscall operations supplied in `struct kernfs_syscall_ops` let kernfs users implement mkdir, rmdir, and rename. Mounted kernfs superblocks are tracked through `root->supers` so removal can update instantiated inodes. Namespace-aware lookup integrates with `kernfs_info(sb)->ns`.

## Risks
Concurrency is the dominant risk. Active references, base references, RCU names/parents, rename locks, `kernfs_rwsem`, `kernfs_iattr_rwsem`, and `kernfs_supers_rwsem` must be acquired in the intended order. Removal temporarily drops locks while draining, so nodes are pinned across drain calls. Directory iteration uses hashes as positions; hash collisions are handled by rbtree ordering but position behavior depends on stable active nodes. Namespace mismatches intentionally warn and fail.

## Test/Build Signals
Build signals include successful linkage with kernfs mount, inode, file, and symlink objects. Runtime signals include creating roots and directories, lookup and negative dentry revalidation, namespace-filtered lookup/readdir, recursive removal during active operations, self-removing files, show/hide of non-directory nodes, rename within and across parents where allowed, ID lookup by generation, and clean reference release without active-ref warnings.
