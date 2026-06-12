# Research: sources/linux/tools/testing/selftests/ublk/common.c

## Purpose
This file provides shared backing-file initialization and teardown helpers for file-backed ublk targets such as loop and stripe.

## Important APIs and Data Structures
`backing_file_tgt_init()` opens each configured backing file or block device, optionally with `O_DIRECT` for the first `nr_direct` files, records sizes, and appends FDs after the ublk char-device FD. `backing_file_tgt_deinit()` fsyncs and closes backing FDs.

## Control Flow
Initialization asserts that only the ublk device FD is present, iterates configured target file names, opens and stats each one, determines size from regular-file length or `BLKGETSIZE64`, and stores FD/size state in `struct ublk_dev`. Teardown loops from fd index 1 through `nr_fds - 1`.

## Dependencies
It depends on `kublk.h`, `open`, `fstat`, `ioctl(BLKGETSIZE64)`, `fsync`, and regular/block device file semantics.

## Integration Points
Loop and stripe target init/deinit functions call these helpers to share validation and FD layout conventions.

## Risks
Failures after opening some files can leave earlier FDs for higher-level cleanup. Only regular files and block devices are accepted. Direct I/O requires alignment behavior handled by target code.

## Test/Build Signals
Successful target init has `dev->nr_fds == nr_backing_files + 1` and populated `backing_file_size[]`. Errors return negative errno-style values such as `-EBADF` or `-EINVAL`.
