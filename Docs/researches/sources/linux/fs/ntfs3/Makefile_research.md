# Research: sources/linux/fs/ntfs3/Makefile

## Purpose
This Makefile builds the `ntfs3` filesystem object and applies a focused warning policy for the ntfs3 subtree.

## Important APIs/Data Structures
The primary build target is `obj-$(CONFIG_NTFS3_FS) += ntfs3.o`. `ntfs3-y` lists the core object files linked into the driver. `ntfs3-$(CONFIG_NTFS3_LZX_XPRESS)` conditionally appends external compression library objects.

## Control Flow
When `CONFIG_NTFS3_FS` is enabled, Kbuild links `attrib.o`, `attrlist.o`, `bitfunc.o`, `bitmap.o`, `dir.o`, and other ntfs3 implementation units into `ntfs3.o`. If `CONFIG_NTFS3_LZX_XPRESS` is enabled, Kbuild also links `lib/decompress_common.o`, `lib/lzx_decompress.o`, and `lib/xpress_decompress.o`.

## Dependencies
The file depends on Kbuild variables, `cc-option`, and the Kconfig symbols from `Kconfig`. It assumes the listed source files exist under the same directory and optional decompression files under `lib/`.

## Integration Points
The object list determines which implementation files are part of the ntfs3 module or built-in driver. Warning flags apply to this subtree and help catch missing declarations, missing prototypes, unused variables, and format attribute issues.

## Risks
Warning policy is stricter than many kernel subtrees; compiler-version differences can expose new warnings. Conditional compression object inclusion must stay aligned with code guarded by `CONFIG_NTFS3_LZX_XPRESS`. Removing an object from `ntfs3-y` can silently break symbols referenced by other ntfs3 files.

## Test/Build Signals
Relevant signals are clean `make fs/ntfs3/` builds with `CONFIG_NTFS3_FS=y` and `m`, plus compression enabled and disabled. W=1-style warnings should remain controlled by the flags here.
