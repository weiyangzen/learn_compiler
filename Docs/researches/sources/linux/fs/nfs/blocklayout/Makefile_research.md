# Research: sources/linux/fs/nfs/blocklayout/Makefile

## Purpose
`fs/nfs/blocklayout/Makefile` builds the pNFS block layout driver composite object when `CONFIG_PNFS_BLOCK` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_PNFS_BLOCK) += blocklayoutdriver.o`.
- `blocklayoutdriver-y += blocklayout.o dev.o extent_tree.o rpc_pipefs.o`.
- The composite driver covers layout operations, device resolution/registration, extent trees, and rpc_pipefs communication.

## Control Flow
There is no runtime flow. Kbuild composes `blocklayoutdriver.o` from the listed objects only when the block layout config is selected. The resulting module/object is then registered by code in `blocklayout.c`.

## Dependencies
Depends on `CONFIG_PNFS_BLOCK`, which itself depends on NFSv4 and device mapper support. It also depends on the presence of sibling sources `blocklayout.c`, `dev.c`, `extent_tree.c`, and `rpc_pipefs.c`.

## Integration Points
Included from `fs/nfs/Makefile` under `obj-$(CONFIG_PNFS_BLOCK) += blocklayout/`. The built object provides module aliases and layoutdriver registration for pNFS block and SCSI layouts.

## Risks
The composite object list must stay aligned with exported prototypes in `blocklayout.h`. Omitting `dev.o`, `extent_tree.o`, or `rpc_pipefs.o` would leave unresolved references from `blocklayout.c`.

## Test/Build Signals
Primary signal is successful `CONFIG_PNFS_BLOCK=m/y` build. Link-time undefined symbols for `bl_*` or `ext_tree_*` functions indicate object-list or prototype drift.
