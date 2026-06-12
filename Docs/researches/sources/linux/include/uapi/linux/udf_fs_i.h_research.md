# Research: sources/linux/include/uapi/linux/udf_fs_i.h

## Purpose
This header exports the UDF filesystem ioctl ABI for extended attributes, volume identifiers, and block relocation.

## Important APIs/Data Structures
The API consists of four ioctl constants: `UDF_GETEASIZE`, `UDF_GETEABLOCK`, `UDF_GETVOLIDENT`, and `UDF_RELOCATE_BLOCKS`. No UDF-specific structs are defined here; payloads are typed as `int`, `void *`, or `long` through ioctl encoding.

## Control Flow
Userspace opens a UDF file or filesystem object and invokes the relevant ioctl. The filesystem fills size, attribute block, or volume identifier buffers, or attempts relocation using the supplied argument.

## Dependencies
The header relies on ioctl macro definitions from the including environment.

## Integration Points
It integrates UDF-aware utilities with the kernel UDF filesystem implementation.

## Risks
Pointer-typed ioctls require callers to size buffers correctly. Because structure details are not captured here, userspace and kernel documentation must agree on payload expectations.

## Test/Build Signals
Build signals are ioctl constant visibility. Runtime signals include successful EA size/block queries and expected errors on non-UDF filesystems or insufficient buffers.
