# Research: sources/linux/include/linux/fs_dirent.h

## Purpose
`fs_dirent.h` centralizes directory entry type constants and conversions between inode mode bits, VFS dentry file types, and on-disk file type codes.

## Important APIs/Data Structures
The file defines `S_DT_SHIFT`, `S_DT()`, `S_DT_MASK`, `DT_*` values used by directory entry interfaces, and `FT_*` filesystem file type values. It declares `fs_ftype_to_dtype()`, `fs_umode_to_ftype()`, and `fs_umode_to_dtype()`.

## Control Flow
There is no complex runtime flow in the header. Callers classify a file mode or filesystem type through the helper declarations, then return or store the corresponding directory entry type.

## Dependencies
It includes `linux/stat.h` and `linux/types.h` for `S_IFMT`, mode definitions, and `umode_t`.

## Integration Points
Directory iteration, readdir/getdents paths, filesystem on-disk dirent parsing, and userspace-facing `d_type` reporting integrate with these constants.

## Risks
Incorrect mapping can expose wrong file types to userspace or filesystems. Unknown or unsupported file types should remain representable via `DT_UNKNOWN` and `FT_UNKNOWN`.

## Test/Build Signals
Build coverage comes from filesystem directory code. Runtime signals include `getdents()`/`readdir()` `d_type` values, symlink/device/socket classification, and filesystems that store compact file type fields.
