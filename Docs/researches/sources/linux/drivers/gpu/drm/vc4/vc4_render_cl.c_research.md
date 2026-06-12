# Research: sources/linux/drivers/gpu/drm/vc4/vc4_render_cl.c

## Purpose
Generates kernel-owned VC4 render command lists. The driver builds RCLs itself because render CL validation is hard and the legal render configurations are limited compared with user-submitted binning CLs.

## Important APIs/Data Structures
- `struct vc4_rcl_setup`: collects read/write GEM objects, generated RCL BO, write offset, and write-BO tracking.
- `rcl_u8()`, `rcl_u16()`, `rcl_u32()`: append command bytes/words to the RCL BO.
- `emit_tile()`: emits per-tile load, coordinates, optional bin-sublist branch, store, EOF, and semaphore sequencing.
- `vc4_create_rcl_bo()`: sizes, allocates, and fills the render command-list BO.
- Surface validators: `vc4_full_res_bounds_check()`, `vc4_rcl_msaa_surface_setup()`, `vc4_rcl_surface_setup()`, `vc4_rcl_render_config_surface_setup()`.
- Public entry: `vc4_get_rcl()`.

## Control Flow
`vc4_get_rcl()` validates tile bounds, validates each submitted RCL surface, ensures there is at least one write target, and calls `vc4_create_rcl_bo()`. The creator computes the exact command-list size, optionally emits clear-color setup, writes tile rendering mode config, iterates tiles in requested order, and calls `emit_tile()` for each tile. At the end it records `exec->ct1ca` and `exec->ct1ea` for command-thread execution.

## Dependencies
- VC4 UAPI submit structures from `uapi/drm/vc4_drm.h`.
- Local `vc4_drv.h` for `vc4_exec_info`, BO creation/use helpers, and unref tracking.
- `vc4_packet.h` for packet opcodes, packet sizes, tiling formats, and load/store/render-config fields.
- `vc4_validate.c` provides `vc4_use_bo()` and `vc4_check_tex_size()` used by surface validation.

## Integration Points
- Called from GPU job submission after binning CL validation and before render command-thread start.
- Records RCL write BOs in `exec->rcl_write_bo` so job completion/synchronization can account for render outputs.
- Branches into binner-generated per-tile lists using `exec->tile_alloc_offset`, `bin_tiles_x`, and `bin_tiles_y`.

## Risks
- Exact size accounting must match emitted packets; mismatch hits `BUG_ON(setup->next_offset != size)`.
- Full-resolution MSAA offsets, 16-byte alignment, tiling bits, and BO bounds checks protect DMA correctness.
- Load ordering requires tile-coordinate packets and no-op stores between pending loads.
- The listed source snapshot shows apparent malformed text around one `rcl_u32()` call and an extra brace in `vc4_rcl_surface_setup()`, which would need build validation.

## Test/Build Signals
- Build validates packet constants and shared validator APIs.
- Runtime signals include rejected invalid RCL surfaces, `DRM_DEBUG` messages for bounds/alignment/format errors, and successful render jobs with correct color/Z/MSAA stores.
