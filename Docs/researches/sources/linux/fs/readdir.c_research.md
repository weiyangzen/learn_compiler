# Research: sources/linux/fs/readdir.c

## Purpose
`readdir.c` implements VFS directory iteration and the old/new directory-entry syscalls. It translates filesystem `iterate_shared` callbacks into userspace `old_readdir`, `getdents`, `getdents64`, and compat dirent records.

## Important APIs/data structures
Exported APIs are `wrap_directory_iterator` and `iterate_dir`. Important syscall callback structures include `readdir_callback`, `getdents_callback`, `getdents_callback64`, and their compat variants. Userspace record layouts include `old_linux_dirent`, `linux_dirent`, `linux_dirent64`, and compat forms.

## Control flow
`iterate_dir` verifies the file has `iterate_shared`, checks read permission and fsnotify permission, takes the inode shared lock, copies `file->f_pos` into `dir_context`, calls the filesystem iterator, writes the resulting position back, emits access notifications, and unlocks. `wrap_directory_iterator` temporarily upgrades from shared to exclusive inode locking for legacy filesystems. Fill callbacks validate names, compute record lengths, check buffer space and inode overflow, write records with unsafe user-copy scopes, advance the output pointer, and defer the final `d_off` update until the next entry or syscall completion.

## Dependencies
The file depends on VFS directory contexts, inode rwsem locking, file descriptor position helpers, security hooks, fsnotify, user-copy helpers, signal handling, compat support, and dirent ABI definitions.

## Integration points
Filesystems expose directory contents by implementing `file_operations->iterate_shared` and calling `dir_emit`-style actors that land in these fill callbacks. User ABI entry points are consumed by libc `readdir` implementations through `getdents64` on modern systems.

## Risks
Dirent ABI layout and alignment are sensitive, especially across compat and old syscall paths. Name validation intentionally rejects slash and invalid lengths but not embedded NUL. `d_off` is updated in the previous record, so user-copy failures can leave partial buffers. Lock conversion in `wrap_directory_iterator` drops and reacquires inode locks, requiring a repeated dead-directory check.

## Test/build signals
Runtime coverage should include `getdents64`, `getdents`, old readdir where configured, compat getdents, large inode numbers causing `-EOVERFLOW`, small output buffers, signal interruption after at least one record, deleted directories, and filesystem iterators using the wrapper path.
