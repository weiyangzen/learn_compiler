# Research: sources/linux/fs/ntfs3/debug.h

## Purpose
This header centralizes ntfs3 logging helpers and basic pointer arithmetic macros used throughout the driver.

## Important APIs/Data Structures
It defines `Add2Ptr(P, I)` and `PtrOffset(B, O)` when not already defined. With `CONFIG_PRINTK`, it declares `ntfs_printk` and `ntfs_inode_printk` with printf-format checking. Without printk, it provides empty inline stubs. Logging macros include `ntfs_err`, `ntfs_warn`, `ntfs_info`, `ntfs_notice`, `ntfs_inode_err`, and `ntfs_inode_warn`.

## Control Flow
There is no complex runtime flow. Preprocessor conditions select either real logging declarations or empty inline functions. The severity macros prepend kernel log-level strings and route messages through the selected print helpers.

## Dependencies
The header forward-declares `struct super_block` and `struct inode`. It relies on kernel `__printf` annotations and log-level constants supplied through surrounding kernel includes.

## Integration Points
Most ntfs3 source files include this header for diagnostics and byte-offset pointer helpers when walking NTFS records. `attrib.c`, `attrlist.c`, and `dir.c` use it directly.

## Risks
`Add2Ptr` and `PtrOffset` intentionally perform raw byte arithmetic, so misuse with unchecked on-disk offsets can lead to invalid memory access. Logging stubs remove diagnostic side effects when printk is disabled, so code must not rely on logging calls for behavior.

## Test/Build Signals
Build coverage should include `CONFIG_PRINTK=y` and disabled printk configurations to ensure both paths compile. Format-string checking should catch mismatched diagnostic arguments during normal compiler builds.
