# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_gmr.c

## Purpose

`vmwgfx_gmr.c` binds and unbinds Guest Memory Regions using SVGA GMR2 FIFO commands. It converts a vmwgfx scatter-gather page iterator into `DEFINE_GMR2` and one or more `REMAP_GMR2` commands that tell the virtual device which guest physical pages belong to a GMR ID.

## Important APIs/data structures

- `VMW_PPN_SIZE` selects 32-bit or 64-bit page-frame-number encoding based on `unsigned long`.
- `VMW_PPN_PER_REMAP` caps a single remap command to a future-safe maximum payload.
- `vmw_gmr_bind()` is the public bind entry point. It starts a `struct vmw_piter` over a `struct vmw_sg_table`, checks `SVGA_CAP_GMR2`, and calls `vmw_gmr2_bind()`.
- `vmw_gmr_unbind()` is the public unbind entry point and emits a zero-page `DEFINE_GMR2` when GMR2 is supported.
- `vmw_gmr2_bind()` and `vmw_gmr2_unbind()` are the internal FIFO command emitters.

## Control flow

Binding starts by initializing a page iterator and advancing to the first page. If there are no pages, bind is a no-op success. If the device lacks `SVGA_CAP_GMR2`, bind fails with `-EINVAL`.

`vmw_gmr2_bind()` computes the command-buffer size for one `SVGA_CMD_DEFINE_GMR2` plus as many `SVGA_CMD_REMAP_GMR2` chunks as needed. It reserves FIFO space, writes the define command with the GMR ID and total page count, then loops over page chunks. Each chunk writes a remap header with offset and count, emits either 32-bit or 64-bit page numbers from `vmw_piter_dma_addr() >> PAGE_SHIFT`, advances the iterator, and updates the remap offset. A `BUG_ON()` verifies the computed and written sizes match before `vmw_cmd_commit()`.

Unbind reserves enough FIFO space for a `DEFINE_GMR2` command with `numPages = 0`, writes it, and commits. If FIFO reservation fails, unbind silently returns.

## Dependencies

The file depends on `vmwgfx_drv.h` for SVGA command definitions, FIFO reservation/commit macros, device capability bits, `struct vmw_private`, `struct vmw_sg_table`, and `struct vmw_piter` helpers. It also relies on DMA addresses being present in the vmwgfx page iterator.

## Integration points

- TTM placement and GMR ID allocation determine the `gmr_id` passed here.
- BO validation/migration paths call these bind/unbind operations when a BO is placed in GMR memory.
- Execbuf relocations later use the GMR ID assigned to a validated BO when patching guest pointers.
- FIFO health and command submission are shared with the rest of vmwgfx command emission.

## Risks

The main risks are command-size miscalculation, 32-bit versus 64-bit PPN layout mismatches, iterator/count inconsistencies, and FIFO reservation failures. `vmw_gmr2_unbind()` does not report reservation failure, so callers cannot directly distinguish a successful unbind command from an unsubmitted one. Incorrect chunking could make the device parse the following FIFO data as page numbers or commands.

## Test/build signals

Build signals are the availability of SVGA GMR2 command structures and vmwgfx page-iterator helpers. Runtime signals include successful GMR-backed BO validation, correct handling of large SG tables that require multiple remap commands, successful unbind on BO eviction/destruction, and no `BUG_ON()` from command-size accounting.
