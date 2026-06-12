# Research: sources/linux/fs/smb/common/fscc.h

## Purpose
This header defines common SMB File System Control Codes and File System Control Class wire structures from MS-FSCC. It supplies packed request/response layouts, information class constants, file attribute flags, filesystem capability flags, notification action codes, and POSIX extension structures shared by SMB client and server code.

## Important APIs/Data Structures
- Reparse point buffers: `reparse_data_buffer`, `reparse_guid_data_buffer`, `reparse_mount_point_data_buffer`, `reparse_symlink_data_buffer`, `reparse_nfs_data_buffer`, and `reparse_wsl_symlink_data_buffer`.
- FSCTL payloads: duplicate extents, integrity information, allocated ranges, query file regions, on-disk volume info, set zero data, and POSIX filesystem info.
- File information layouts: `smb2_file_all_info`, `FILE_BASIC_INFO`, directory information structs, `smb2_file_eof_info`, link/rename info, `smb2_file_network_open_info`, and file notify info.
- Filesystem information classes such as `FS_VOLUME_INFORMATION`, `FS_SIZE_INFORMATION`, `FS_ATTRIBUTE_INFORMATION`, `FS_SECTOR_SIZE_INFORMATION`, and `FS_POSIX_INFORMATION`.
- Capability and attribute flags such as `FILE_SUPPORTS_SPARSE_FILES`, `FILE_SUPPORTS_EXTENDED_ATTRIBUTES`, `FILE_NAMED_STREAMS`, and the `FILE_ATTRIBUTE_*` mask family.

## Control Flow
The header has no runtime flow. It defines packed wire layouts with flexible array tails for variable-length protocol payloads. Consumers fill these structs before issuing SMB2 query/set info or ioctl requests, or cast validated response buffers to these layouts after checking sizes and offsets.

## Dependencies
The file depends on kernel fixed-width types, little-endian annotations, `__packed`, flexible array helpers, `struct_group`/`__struct_group`, and `static_assert` support from the kernel build environment.

## Integration Points
SMB2/SMB3 create, query info, set info, ioctl, xattr, reparse, copy-offload, filesystem-stat, and notification code use these definitions to match Windows protocol wire formats. `xattr.c` uses `FILE_BASIC_INFO` for DOS attributes and creation time changes.

## Risks
- Packed protocol structs must stay byte-accurate with MS-FSCC; field alignment or type mistakes can corrupt network payloads.
- Variable-length arrays require external bounds checking before access.
- The file in this subset shows a duplicated `typedef struct file_basic_info` line before `FILE_BASIC_INFO`; if present in the actual build input, that is a compile-breaking signal or extraction artifact that needs verification outside this report task.
- Several structs contain opaque file handles or mixed-endian fields, so consumers must avoid inappropriate byte swapping.

## Test/Build Signals
Compile-time signals include successful inclusion in SMB client/server code and static assertions for link and rename info offsets. Runtime signals include ioctl tests for copychunk, duplicate extents, zero data, integrity, reparse point reads, directory enumeration parsing, filesystem information queries, notification parsing, and POSIX extension statfs behavior.
