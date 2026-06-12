# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/clearstate_gfx9.h

## Purpose

`clearstate_gfx9.h` contains the AMDGPU GFX9 clear-state context register image. It provides static register payloads that can be emitted by the graphics driver to reset context state to known defaults for GFX9 ASICs.

The table spans depth-buffer state, coherency/window/scissor state, viewport and clip registers, shader and geometry context, and color-buffer targets. It is a generated-looking data header rather than handwritten control logic.

## Important APIs And Data Structures

The file defines eight `static const unsigned int gfx9_SECT_CONTEXT_def_N[]` arrays. Register comments identify entries such as `DB_RENDER_CONTROL`, `PA_SC_SCREEN_SCISSOR_BR`, `COHER_DEST_BASE_HI_0`, and the repeated `CB_COLORn_*` blocks. `HOLE` comments preserve unused register slots inside otherwise contiguous ranges.

`gfx9_SECT_CONTEXT_defs[]` describes the ranges:

- `gfx9_SECT_CONTEXT_def_1` starts at `0x0000a000` and spans 212 dwords.
- `gfx9_SECT_CONTEXT_def_2` starts at `0x0000a0d6` and spans 282 dwords.
- `gfx9_SECT_CONTEXT_def_3` starts at `0x0000a1f5` and spans 4 dwords.
- `gfx9_SECT_CONTEXT_def_4` starts at `0x0000a200` and spans 157 dwords.
- `gfx9_SECT_CONTEXT_def_5` starts at `0x0000a2a0` and spans 2 dwords.
- `gfx9_SECT_CONTEXT_def_6` starts at `0x0000a2a3` and spans 1 dword.
- `gfx9_SECT_CONTEXT_def_7` starts at `0x0000a2a5` and spans 66 dwords.
- `gfx9_SECT_CONTEXT_def_8` starts at `0x0000a2f5` and spans 155 dwords.

`gfx9_cs_data[]` wraps the context extent list in a `SECT_CONTEXT` section and terminates with `SECT_NONE`.

## Control Flow

The file has no functions. The clear-state path consumes it by iterating `gfx9_cs_data[]` and then each `gfx9_SECT_CONTEXT_defs[]` entry until the zero sentinel.

Within each extent, array index plus base register gives the target register offset. This means placeholder entries are part of the control contract even though they carry no useful state value.

## Dependencies

The header relies on the including source file to define `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE`. It requires no local include because it uses `unsigned int`.

The register names in comments are documentation only. They must be kept consistent with the GFX9 register map by the generator or maintainer.

## Integration Points

`gfx9_cs_data` is the GFX9-specific clear-state table consumed by AMDGPU graphics initialization or command emission code. It shares the same descriptor format as SI, VI, GFX10, GFX11, and GFX12 clear-state headers.

The static symbols imply inclusion into a GFX implementation file rather than external linkage from a separately compiled object.

## Risks

This file has no include guard, so repeated inclusion in one translation unit would cause static symbol redefinition.

Large register tables are fragile. Adding or deleting a `HOLE` entry changes the register alignment for every following value in that extent. Incorrect defaults for color/depth compression, scissor bounds, or coherency registers can break rendering or cause hardware hangs.

The descriptor counts must match the actual array lengths. The compiler will not automatically validate that the numeric count in each `cs_extent_def` equals the initializer element count.

## Test And Build Signals

Build coverage should compile the GFX9 AMDGPU path and catch missing descriptor definitions or duplicate static definitions. Since the file itself contains no code, build success mainly validates inclusion context.

Runtime validation should include GFX9 driver probe, graphics ring tests, context switching, and workloads covering depth, stencil, viewport/scissor, and multiple color render targets. GPU hangs, command submission failures, or deterministic render-state corruption are the important failure signals.
