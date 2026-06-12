# Research: sources/linux/fs/ntfs/reparse.h

## Purpose
`reparse.h` declares the NTFS reparse point interface used by inode and directory operations.

## Important APIs/Data Structures
- `extern __le16 reparse_index_name[]` exposes the UTF-16 `$R` index name.
- `ntfs_make_symlink()` reads reparse data and returns a Linux mode type for symlink/special-file interpretation.
- `ntfs_reparse_tag_dt_types()` maps reparse metadata to directory-entry type.
- `ntfs_reparse_set_wsl_symlink()` and `ntfs_reparse_set_wsl_not_symlink()` create WSL-compatible reparse data.
- `ntfs_delete_reparse_index()` removes index entries during deletion.
- `ntfs_remove_ntfs_reparse_data()` is declared for removing reparse data, though no implementation is present in the listed source file.

The declarations use `struct ntfs_inode`, `struct ntfs_volume`, `mode_t`, and UTF-16 target buffers.

## Control Flow
The header has no runtime control flow. It separates consumers such as `namei.c` from the implementation details of `$Extend/$Reparse` lookup, attribute update, and index mutation in `reparse.c`.

## Dependencies
The header itself has only include guards and relies on includers to provide type definitions. The implementation depends on NTFS attribute, index, MFT, and volume code.

## Integration Points
Creation paths use the WSL setters for symlinks and special files. Deletion paths use index cleanup. Inode initialization and directory enumeration use the read/mapping helpers.

## Risks
The declared `ntfs_remove_ntfs_reparse_data()` should be checked against the final link set during build; if no implementation exists in the broader project, references would fail at link time. Callers must pass valid NTFS inodes and correctly encoded target buffers.

## Test/Build Signals
Build signals are prototype consistency and resolution of every declared symbol. Runtime signals are successful symlink/special-file creation, deletion cleanup, and correct directory-entry type mapping.
