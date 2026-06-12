# Research: sources/linux/io_uring/fs.c

## Purpose
`fs.c` implements io_uring filesystem namespace operations: rename, unlink/rmdir, mkdir, symlink, and hardlink.

## Important APIs/Data Structures
Command structs `io_rename`, `io_unlink`, `io_mkdir`, and `io_link` store dirfds, flags, modes, and `struct delayed_filename` values. Public APIs include prep/issue/cleanup functions declared in `fs.h`.

## Control Flow
Prep functions validate reserved SQE fields and reject fixed-file mode, import user pathnames with delayed filename helpers, mark requests as needing cleanup, and force async execution. Issue functions complete delayed filenames, call VFS helpers such as `filename_renameat2()`, `filename_unlinkat()`, `filename_mkdirat()`, `filename_symlinkat()`, or `filename_linkat()`, clear cleanup state, set CQE results, and complete. Cleanup functions dismiss delayed filenames if the request is abandoned before issue.

## Dependencies
The implementation depends on VFS internal filename helpers, io_uring request command storage, UAPI SQE fields, and async request cleanup flags.

## Integration Points
Opcode definitions dispatch to these handlers. Cleanup callbacks are used by io_uring core when a prepared request fails or is canceled before issue.

## Risks
Path import and cleanup must be paired exactly to avoid leaks. All operations force async because namespace operations can block. Reserved SQE fields provide ABI validation; relaxing them can create ambiguous UAPI behavior.

## Test/Build Signals
Runtime tests should compare io_uring filesystem operations against direct syscalls, including invalid flags, fixed-file rejection, path copy failures, and cleanup on cancellation.
