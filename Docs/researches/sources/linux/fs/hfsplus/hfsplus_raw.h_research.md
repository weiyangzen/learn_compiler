# Research: sources/linux/fs/hfsplus/hfsplus_raw.h

## Purpose
Provides the HFS+ raw-format include boundary. In this source snapshot it does not define on-disk structures directly; it wraps include guards around `linux/hfs_common.h`, where the shared HFS/HFS+ on-disk types and constants are expected to come from.

## Important APIs/Data Structures
No new structs, functions, or constants are declared in this file. Its important role is making types such as HFS+ volume headers, catalog entries, fork records, extents, Unicode strings, and constants visible to HFS+ implementation files through one local header.

## Control Flow
There is no runtime control flow. Compile-time flow is simply include guard entry, inclusion of Linux integer types, and inclusion of common HFS format definitions.

## Dependencies
Depends on `<linux/types.h>` for fixed-width kernel integer types and `<linux/hfs_common.h>` for raw filesystem format definitions. All listed implementation files include either this header directly or indirectly through `hfsplus_fs.h`.

## Integration Points
`hfsplus_fs.h` includes this file and then exposes raw HFS+ types throughout the driver. `inode.c`, `ioctl.c`, `super.c`, and `unicode.c` use raw structures and constants whose availability is routed through this header boundary.

## Risks
Because this file is intentionally thin, its main risk is hidden coupling: readers may expect local raw-structure definitions but must inspect `linux/hfs_common.h` to understand layout details. Any incompatible change in the common header would affect all HFS+ code compiled through this wrapper.

## Test/Build Signals
A successful HFS+ build proves this wrapper provides all raw-format symbols needed by the implementation files. There are no direct runtime tests for this file; failures would surface as compile errors or as on-disk structure interpretation bugs in mount, inode, partition, and Unicode paths.
