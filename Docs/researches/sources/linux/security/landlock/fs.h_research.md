# Research: sources/linux/security/landlock/fs.h

## Purpose
Declares Landlock filesystem security blobs and filesystem rule/hook entry points.

## Important APIs and Data Structures
- `struct landlock_inode_security` stores an RCU weak pointer to a Landlock object tied to an inode.
- `struct landlock_file_security` stores open-time allowed access, optional audit deny masks, file-owner signal scope layer, and a copied file-owner subject.
- `struct landlock_superblock_security` tracks pending inode releases during superblock teardown.
- `landlock_file()`, `landlock_inode()`, and `landlock_superblock()` compute blob pointers using `landlock_blob_sizes`.
- `landlock_append_fs_rule()` and `landlock_add_fs_hooks()` are exported within Landlock.

## Control Flow
The setup code registers blob sizes. `fs.c` fills and consumes these blobs during rule insertion, access checks, file open, later file operations, and superblock deletion.

## Dependencies
Depends on VFS structures, Landlock access/cred/ruleset/setup headers, and LSM blob offsets.

## Integration Points
Used by `setup.c` for blob sizing, `fs.c` for enforcement, and syscall code outside this subset for adding filesystem rules.

## Risks
The inode object pointer is weak and RCU-protected, so callers must observe the documented locking rules. File-security state persists across descriptor passing, which is intentional and must not be reset on current credential changes.

## Test/Build Signals
Compile-time assertion ensures `fown_layer` can identify all layers when audit is enabled. Runtime signals include stable open-time access behavior and clean inode object teardown at unmount.
