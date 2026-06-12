# Research: sources/linux/io_uring/statx.c

## Purpose
Implements io_uring `statx`, including delayed pathname handling and forced async execution.

## Important APIs/Data Structures
`struct io_statx` stores optional file, dirfd, mask, flags, delayed filename, and user statx output buffer. Public functions are `io_statx_prep`, `io_statx`, and `io_statx_cleanup`.

## Control Flow
Prep rejects unsupported SQE fields and fixed-file use, reads dirfd/mask/path/output/flags, imports the pathname with `delayed_getname_uflags`, marks cleanup, and forces async. Issue completes the delayed filename and calls `do_statx`, then stores the result. Cleanup dismisses delayed filename state if the request is canceled before issue.

## Dependencies
Depends on VFS `do_statx`, delayed filename helpers from fs internals, and core request completion helpers.

## Integration Points
Operation dispatch wires prep/issue/cleanup for `IORING_OP_STATX`. The path handling follows the same delayed-name pattern as open and xattr.

## Risks
Pathname cleanup must be balanced. Because `statx` may block, issuing in nonblocking context is warned against and prep forces async.

## Test/Build Signals
Build validates `do_statx` and internal fs include usage. Runtime signals include valid statx, bad path pointers, invalid SQE fields, fixed-file rejection, and cancellation cleanup.
