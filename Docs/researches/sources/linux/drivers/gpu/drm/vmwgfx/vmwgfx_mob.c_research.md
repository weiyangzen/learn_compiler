# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_mob.c

## Purpose
Manages Guest Memory Objects and object tables for guest-backed vmwgfx resources. It builds MOB page tables, binds/unbinds MOBs to device IDs, and sets up the SVGA object tables needed for surfaces, contexts, shaders, screen targets, and DX contexts.

## Important APIs/data structures
Important structures are `vmw_mob` and the object-table metadata arrays `pre_dx_tables` and `dx_tables`. Exported functions include `vmw_otables_setup()`, `vmw_otables_takedown()`, `vmw_mob_create()`, `vmw_mob_destroy()`, `vmw_mob_bind()`, and `vmw_mob_unbind()`.

## Control flow
Object-table setup chooses pre-DX or DX tables, allocates a backing BO, pins it, then emits `SVGA_3D_CMD_SET_OTABLE_BASE64` commands for each enabled table. MOB binding derives a root page directly for single-page objects or allocates and fills a multi-level page table BO for larger objects, then emits `SVGA_3D_CMD_DEFINE_GB_MOB64`. Unbind emits `SVGA_3D_CMD_DESTROY_GB_MOB`, fences page-table storage, and decrements FIFO resource accounting.

## Dependencies
Depends on vmwgfx BO/TTM helpers, scatter-gather page iterators, highmem mapping, SVGA3D MOB and object-table command definitions, FIFO command reservation, and `CONFIG_64BIT` to choose 32-bit versus 64-bit PPN entries.

## Integration points
Resource validation and buffer-object backing use these MOB functions to make guest memory visible to the virtual GPU. Object tables are initialized during device setup before command-buffer resources such as views, shaders, and contexts can be used.

## Risks
The page-table builder has strict assumptions on reservation success and page-table depth, enforced with `BUG_ON()`. FIFO allocation failure during bind must unwind resource accounting and newly populated page-table BOs correctly.

## Test/build signals
Build coverage is the vmwgfx module across 32-bit and 64-bit configurations. Runtime signals include successful guest-backed resource creation, object-table setup on DX and pre-DX devices, and clean takedown without leaked pinned BOs.
