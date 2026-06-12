# Research: sources/linux/fs/efivarfs/internal.h

## Purpose
This header defines efivarfs-private data structures and function prototypes shared by file, inode, superblock, and EFI variable helper code.

## Important APIs/Data Structures
Important structures include `struct efivarfs_mount_opts`, `struct efivarfs_fs_info`, `struct efi_variable`, and `struct efivar_entry`. `efivar_entry()` converts from an embedded VFS inode to its efivar entry. The header declares variable enumeration, get/set/delete/size helpers, validation helpers, filename conversion, presence checks, file operations, directory inode operations, and inode allocation.

## Control Flow
The header itself has no runtime control flow. It defines the shared contracts used by the efivarfs implementation: VFS code receives `struct inode` or `struct dentry` objects and converts them into `struct efivar_entry` objects that carry the firmware variable name and GUID.

## Dependencies
It depends on `<linux/efi.h>` for EFI character, GUID, and variable constants, and on VFS declarations included by the C files that consume the prototypes.

## Integration Points
All efivarfs source files include this header. It is the integration boundary between VFS-facing files (`file.c`, `inode.c`, `super.c`) and firmware-facing helpers (`vars.c`).

## Risks
The embedded-inode layout in `struct efivar_entry` makes `container_of` correctness essential. Changes to `open_count` or `removed` semantics must be coordinated with file open/release and variable deletion paths. Prototype mismatches here would break cross-file compile-time linkage.

## Test/Build Signals
Build signals include successful compilation of all efivarfs objects against this shared interface. Runtime signals are indirect: correct inode-to-entry conversion, stable mount option ownership, and consistent helper behavior across file and superblock paths.
