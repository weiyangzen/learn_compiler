# Research: sources/linux/fs/quota/quotaio_v1.h

## Purpose
`quotaio_v1.h` defines the on-disk record layout and constants for the old VFS quota format consumed by `quota_v1.c`.

## Important APIs/data structures
The central data structure is `struct v1_disk_dqblk`, containing 32-bit block and inode limits/counts plus `unsigned long` block and inode grace expiration fields. `MAX_IQ_TIME` and `MAX_DQ_TIME` define default one-week grace periods. `v1_dqoff(UID)` maps an id directly to its byte offset in the fixed record array.

## Control flow
The header has no executable control flow. `quota_v1.c` uses the offset macro to read and write the id's fixed record, and it uses the defaults when the root record does not store grace times.

## Dependencies
It depends on `linux/types.h` for fixed-width integer types. The layout is consumed by VFS quota I/O and therefore by filesystem `quota_read`/`quota_write` callbacks.

## Integration points
`quota_v1.c` includes this header to convert between disk records and `struct mem_dqblk`. `dquot.c` reaches these structures indirectly through v1 format callbacks after `QFMT_VFS_OLD` is selected.

## Risks
The use of `unsigned long` makes the disk format depend on kernel word size, which is a compatibility concern for sharing quota files across architectures. The direct id-to-offset array model can produce sparse files with large offsets. Any change to field order or `v1_dqoff` breaks old quota-file compatibility.

## Test/build signals
Build coverage is inclusion by `quota_v1.c`. Runtime signals include old-format quota-on, reads and writes for multiple ids, persistence of default and configured grace times, and architecture/compat tests for time-field size where relevant.
