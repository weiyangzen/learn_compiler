# Research: sources/linux/fs/hfsplus/ioctl.c

## Purpose
Implements the HFS+-specific ioctl surface. The only supported command is `HFSPLUS_IOC_BLESS`, which marks a file and its containing directory in the volume header finder-info fields so firmware or platform tooling can treat the filesystem as bootable.

## Important APIs/Data Structures
The public entry point is `hfsplus_ioctl(struct file *file, unsigned int cmd, unsigned long arg)`. The private helper `hfsplus_ioctl_bless()` uses `struct hfsplus_sb_info`, `struct hfsplus_vh`, dentry metadata, `CAP_SYS_ADMIN`, and the `vh_mutex`. The command number is declared in `hfsplus_fs.h`.

## Control Flow
`hfsplus_ioctl()` switches on `cmd`; `HFSPLUS_IOC_BLESS` calls the bless helper and all unknown commands return `-ENOTTY`. Blessing checks `CAP_SYS_ADMIN`, locks `sbi->vh_mutex`, writes finder-info entries in both the primary and backup in-memory volume headers, and unlocks. Finder info 0 and 5 receive the parent directory CNID, while finder info 1 receives the hard-link-aware CNID stored in `dentry->d_fsdata`.

## Dependencies
Depends on VFS file/dentry/inode accessors, capability checking, user-access command typing, and HFS+ superblock/volume-header structures. It assumes later superblock commit paths in `super.c` will persist the modified in-memory volume headers.

## Integration Points
Registered through `hfsplus_file_operations.unlocked_ioctl` in `inode.c`. It mutates `sbi->s_vhdr` and `sbi->s_backup_vhdr`, which are committed by `hfsplus_commit_superblock()` or sync/unmount paths in `super.c`.

## Risks
The helper accepts a user pointer parameter but does not currently read it; behavior is entirely based on the opened file. Correct hard-link behavior depends on `dentry->d_fsdata` holding the link file ID rather than only the inode number. The function updates memory only; if no later sync occurs, persistence depends on normal dirty/sync behavior elsewhere.

## Test/Build Signals
Build signals include `HFSPLUS_IOC_BLESS` being visible from the header and the file operations table linking the ioctl. Runtime testing should verify non-admin callers receive `-EPERM`, unknown commands receive `-ENOTTY`, and a blessed file results in updated finder-info values after sync or unmount.
