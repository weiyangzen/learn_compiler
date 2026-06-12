# Research: sources/linux/fs/adfs/dir_f.h

## Purpose
Defines packed on-disk structures and constants for ADFS F-format directories.

## Important APIs/data structures
Key definitions are `struct adfs_dirheader`, `ADFS_NEWDIR_SIZE`, `ADFS_NUM_DIR_ENTRIES`, `struct adfs_direntry`, `ADFS_F_NAME_LEN`, `struct adfs_olddirtail`, and `struct adfs_newdirtail`.

## Control flow
There is no runtime flow; the structs describe fixed byte layouts used by `dir_f.c` to parse and update directory headers, entries, and tails.

## Dependencies
Depends on fixed-width kernel integer types and packed layout support.

## Integration points
Included by `dir_f.c` as the format contract for F-directory validation and entry conversion.

## Risks
Any padding or field-size change would corrupt on-disk interpretation. Constants must match the checkbyte and entry-offset algorithms in `dir_f.c`.

## Test/build signals
Build signal is compile-time layout use by `dir_f.c`; runtime signal is correct parsing of 2048-byte F-format directories.
