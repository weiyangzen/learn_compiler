# Research: sources/linux/fs/adfs/dir_f.c

## Purpose
Implements ADFS E/F-format directory parsing, validation, iteration, and update/commit operations.

## Important APIs/data structures
Important helpers are `adfs_readval`, `adfs_writeval`, `adfs_dir_checkbyte`, `adfs_f_validate`, `adfs_f_read`, `adfs_dir2obj`, `adfs_obj2dir`, `__adfs_dir_get`, `adfs_f_setpos`, `adfs_f_getnext`, `adfs_f_iterate`, `adfs_f_update`, `adfs_f_commit`, and operation table `adfs_f_dir_ops`. It uses packed structures from `dir_f.h`.

## Control flow
Read loads exactly `ADFS_NEWDIR_SIZE`, points header/tail into the directory buffers, validates sequence/name/reserved/checkbyte fields, and records the parent ID. Iteration walks 26-byte entries until an empty name or entry limit. Update searches entries by indirect address, rewrites mutable object fields, and commit increments sequence numbers and recomputes the check byte before validation.

## Dependencies
Depends on common directory buffer helpers from `dir.c`, ADFS object fixup, superblock block size, and F-format on-disk structs/macros.

## Integration points
Registered through `adfs_f_dir_ops` and selected by superblock code for E/F-format directories; common lookup/update/iterate code calls these callbacks.

## Risks
Checkbyte logic spans buffer boundaries and relies on precise offsets such as header at 0 and tail around 2007/2008. Only 77 entries are supported. Write updates identify objects by indirect address, so duplicates or corrupt entries can misdirect changes.

## Test/build signals
Runtime signals include successful validation of known-good F directories, rejection of corrupt checkbytes, correct listing of up to 77 entries, and update/commit preserving validation.
