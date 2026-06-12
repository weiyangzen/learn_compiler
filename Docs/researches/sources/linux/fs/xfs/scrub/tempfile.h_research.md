# Research: sources/linux/fs/xfs/scrub/tempfile.h

## Purpose
This header exposes the online-repair temporary file API. It allows repair code to create staging inodes, lock and unlock them consistently, preallocate and populate their contents, roll transactions, copy local forks, and detect repair temp files.

## Important APIs/data structures
The enabled API declares `xrep_tempfile_create`, `xrep_tempfile_rele`, `xrep_tempfile_adjust_directory_tree`, IOLOCK/ILOCK helpers, `xrep_tempfile_prealloc`, callback type `xrep_tempfile_copyin_fn`, `xrep_tempfile_copyin`, `xrep_tempfile_set_isize`, `xrep_tempfile_roll_trans`, `xrep_tempfile_copyout_local`, and `xrep_is_tempfile`.

## Control flow
Repair setup creates a temp file with an inode mode appropriate for the metadata being rebuilt. Repair code then locks it, preallocates or writes content, possibly rolls transactions while keeping inode joins current, and finally exchanges or copies contents into the target. Teardown releases the temp file through `xrep_tempfile_rele`.

## Dependencies
The declarations depend on `struct xfs_scrub`, XFS file offset/block count types, fork ids, buffer types, and `CONFIG_XFS_ONLINE_REPAIR`. The copy-in callback receives scrub state, the buffer to prepare, and caller-private data.

## Integration points
`rtsummary_repair.c` uses regular-tempfile preallocation/copy-in/set-size helpers. `symlink_repair.c` uses temp symlink creation, lock helpers, local copyout, and release behavior. `scrub.c` relies on the stubbed release and lock behavior compiling in non-repair builds.

## Risks
The header documents no ownership in types, so callers must follow the implementation preconditions for inode locks, transaction joins, and file mode. Disabled-build stubs cover only a small subset of functions, so repair-specific callers must remain inside repair configuration guards.

## Test/build signals
Build with online repair enabled and disabled. Disabled builds should compile through the fallback `xrep_tempfile_iolock_both`, `xrep_is_tempfile(false)`, no-op release, and no-op metadir adjustment. Enabled builds should link all implementation functions from `tempfile.c`.
