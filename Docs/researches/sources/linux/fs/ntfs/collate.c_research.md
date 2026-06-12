# Research: sources/linux/fs/ntfs/collate.c

## Purpose
`collate.c` implements NTFS collation rule comparisons for index keys. It compares binary blobs, filename attributes, single little-endian unsigned longs, and arrays of little-endian unsigned longs according to the collation rule stored on disk.

## Important APIs/data structures
- `ntfs_collate(struct ntfs_volume *vol, __le32 cr, const void *data1, u32 data1_len, const void *data2, u32 data2_len)` is the exported dispatcher.
- Internal comparators are `ntfs_collate_binary`, `ntfs_collate_file_name`, `ntfs_collate_ntofs_ulong`, and `ntfs_collate_ntofs_ulongs`.
- Uses `struct ntfs_volume` for the superblock and upcase table required by filename collation.

## Control flow
- Binary collation uses `memcmp` over the shorter length, then orders shorter data before longer data when prefixes match.
- Single-ULONG collation validates both lengths are exactly four bytes, converts from little endian, and returns -1/0/1.
- ULONG-array collation validates equal 4-byte-aligned lengths, compares each little-endian element until a difference, and returns integer comparison.
- Filename collation first compares case-insensitively with the volume upcase table, then case-sensitively to break ties.
- `ntfs_collate` switches on `cr` and logs/returns `-EINVAL` for unknown rules.

## Dependencies
- Includes `collate.h`, `debug.h`, `ntfs.h`, and `<linux/sort.h>`.
- Depends on filename comparison helpers, upcase table state in `ntfs_volume`, endian helpers, `cmp_int`, and NTFS error logging.

## Integration points
- Index lookup/insert paths use collation to maintain NTFS B-tree ordering for directories and other indexed attributes.
- `collate.h` exposes the dispatcher and rule support predicate used by index validation/open code.

## Risks
- `ntfs_collate_ntofs_ulongs` returns `-1` for invalid lengths, which is also a legitimate ordering result; callers cannot distinguish malformed input from less-than ordering unless they validate first.
- Filename collation depends on a valid volume upcase table and well-formed filename attribute payloads.
- Unknown rules are rejected, so unsupported NTFS indexes will fail lookup or mount-time validation depending on caller behavior.

## Test/build signals
- Unit-style tests should compare prefix binary ordering, exact and malformed ULONG lengths, multi-ULONG ordering, filename case-insensitive ties, and unknown collation rules.
- Build should validate that `COLLATION_*` constants are available and endian switch cases remain compile-time constants.
