# Research: sources/linux/tools/testing/selftests/ublk/metadata_size.c

## Purpose
This standalone utility queries logical block metadata capabilities for a block device and prints selected fields for shell tests.

## Important APIs and Data Structures
It opens the path argument read-only and issues `ioctl(fd, FS_IOC_GETLBMD_CAP, &cap)` into `struct logical_block_metadata_cap`, printing `metadata_size`, `pi_offset`, and `pi_tuple_size`.

## Control Flow
`main()` validates that exactly one block-device path is supplied, opens it, performs the ioctl, prints fields, and returns nonzero on usage, open, or ioctl errors.

## Dependencies
It depends on `<linux/fs.h>` exposing `FS_IOC_GETLBMD_CAP`, block-device support for logical block metadata capability queries, and standard open/ioctl calls.

## Integration Points
It is built as an extended ublk selftest utility and sourced indirectly by `test_common.sh` helpers `_get_metadata_size()`.

## Risks
The utility assumes the target kernel and headers support the ioctl. It does not close the fd explicitly before process exit, which is harmless. Output parsing by shell helpers depends on exact label text.

## Test/Build Signals
Success prints three numeric lines. Failure prints usage, open perror, or ioctl perror and exits 1.
