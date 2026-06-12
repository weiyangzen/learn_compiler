# Research: sources/linux/io_uring/advise.c

## Purpose
`advise.c` implements io_uring operations for `madvise` and `fadvise`, letting users submit memory and file advisory calls through SQEs.

## Important APIs/Data Structures
`struct io_madvise` stores address, length, advice, and file placeholder. `struct io_fadvise` stores file, offset, length, and advice. Public handlers are `io_madvise_prep()`, `io_madvise()`, `io_fadvise_prep()`, and `io_fadvise()`.

## Control Flow
Prep functions validate unused SQE fields, copy parameters with `READ_ONCE()`, normalize length from legacy fields, and set `REQ_F_FORCE_ASYNC` for operations that may block. Issue functions call `do_madvise()` or `vfs_fadvise()`, set request results, and complete the CQE.

## Dependencies
The implementation depends on io_uring request command storage, UAPI SQE fields, `do_madvise()`, `vfs_fadvise()`, `CONFIG_ADVISE_SYSCALLS`, and `CONFIG_MMU`.

## Integration Points
Operation definitions dispatch prep/issue callbacks declared in `advise.h`. Requests use `req->file` for fadvise and `current->mm` for madvise.

## Risks
Field overloading between `addr`, `off`, and `len` must stay compatible with io_uring UAPI. Nonblocking issue is forbidden for forced-async advice types. Unsupported MMU/advice configs return `-EOPNOTSUPP`.

## Test/Build Signals
Build coverage should include configs with and without `CONFIG_ADVISE_SYSCALLS` and `CONFIG_MMU`. Runtime signals are CQE results matching `madvise(2)`/`posix_fadvise(2)` behavior and `-EINVAL` for reserved SQE fields.
