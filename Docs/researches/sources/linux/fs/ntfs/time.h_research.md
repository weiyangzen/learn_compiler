# Research: sources/linux/fs/ntfs/time.h

## Purpose
This header converts between Linux `timespec64` UTC timestamps and NTFS timestamps. NTFS stores time as 100 ns intervals since 1601-01-01 UTC; Linux stores seconds and nanoseconds since 1970-01-01 UTC.

## Important APIs/Data Structures
`NTFS_TIME_OFFSET` is the second offset between the NTFS and Unix epochs. `utc2ntfs()` converts `struct timespec64` to little-endian `__le64`. `get_current_ntfs_time()` obtains coarse real time and converts it. `ntfs2utc()` converts an on-disk little-endian NTFS time to `struct timespec64`.

## Control Flow
Conversion to NTFS adds the epoch offset to `tv_sec`, scales seconds by 10,000,000, adds `tv_nsec / 100`, and endian-converts the result. Conversion from NTFS subtracts the scaled epoch offset, divides by 10,000,000 with `div_s64_rem`, and multiplies the remainder by 100 to recover nanoseconds.

## Dependencies
The file depends on `<linux/time.h>` for `timespec64` and `<asm/div64.h>` for signed division helpers. It uses standard CPU/little-endian conversion helpers.

## Integration Points
Timestamp helpers are used by inode and metadata update paths that need NTFS on-disk time fields. The header-only implementation keeps conversion cheap for frequent inode updates.

## Risks
Sub-100 ns precision is truncated when converting from Linux to NTFS. Negative or very old NTFS values are represented through signed arithmetic in `ntfs2utc`, so callers must tolerate pre-1970 `timespec64` results. `get_current_ntfs_time()` uses coarse time, which is suitable for filesystem metadata granularity but not high-precision timing.

## Test/Build Signals
Useful tests include round-tripping known epoch values: 1601-01-01, 1970-01-01, and contemporary timestamps. Build signals are simple header compilation across 32-bit and 64-bit architectures because `div_s64_rem` and endian conversions must remain portable.
