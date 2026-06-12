# Research: sources/linux/fs/freevxfs/vxfs_extern.h

## Purpose
This header centralizes cross-file prototypes and exported operation tables inside the FreeVxFS driver.

## Important APIs/Data Structures
It declares `vxfs_bmap1()`, `vxfs_read_fshead()`, `vxfs_immed_aops`, `vxfs_dumpi()` under diagnostic builds, inode getters, `vxfs_evict_inode()`, directory operation tables, `vxfs_read_olt()`, `vxfs_aops`, `vxfs_get_page()`, `vxfs_put_page()`, and `vxfs_bread()`.

## Control Flow
There is no executable control flow. The header records the internal call graph boundary among mapping, mount metadata discovery, inode loading, directory operations, OLT parsing, and shared page/buffer helpers.

## Dependencies
The header forward-declares kernel and VxFS structures to avoid forcing every includer to load full definitions. It relies on implementation files to include concrete headers before dereferencing types.

## Integration Points
Every FreeVxFS C file uses this header to call helpers implemented in sibling files. It is the main internal ABI of the `freevxfs.o` linked object.

## Risks
Prototype drift would cause build failures or incorrect linkage across objects. Since the file declares operation tables, missing definitions in the Makefile object list would surface at link time.

## Test/Build Signals
Build signals are clean cross-object compilation and linking. Runtime signals are indirect: all driver phases from mount through readpage rely on these declared helpers resolving correctly.
