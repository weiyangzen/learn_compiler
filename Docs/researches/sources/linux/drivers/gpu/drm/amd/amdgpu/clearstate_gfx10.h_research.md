# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/clearstate_gfx10.h

## Purpose

`clearstate_gfx10.h` provides the GFX10 clear-state register image used by AMDGPU command submission setup code to restore a known graphics context state. It is a data-only header: the file does not implement logic, but declares register-value arrays for GFX10 context registers and exposes them through section/extent descriptor tables.

The clear-state data covers depth buffer, scissor/window, viewport/clip, shader/geometry, and color buffer register ranges. Most values are zeroed defaults, with a few nonzero architectural defaults such as scissor bounds and cache-control values.

## Important APIs And Data Structures

The file defines eight `static const unsigned int gfx10_SECT_CONTEXT_def_N[]` arrays. Each array is a contiguous register payload for one context-register extent, with comments naming the intended hardware register or a `HOLE` placeholder where the address range contains unused/reserved slots.

`gfx10_SECT_CONTEXT_defs[]` maps those arrays to register-space extents:

- `gfx10_SECT_CONTEXT_def_1` starts at `0x0000a000` and spans 215 dwords.
- `gfx10_SECT_CONTEXT_def_2` starts at `0x0000a0d8` and spans 272 dwords.
- `gfx10_SECT_CONTEXT_def_3` starts at `0x0000a1f5` and spans 4 dwords.
- `gfx10_SECT_CONTEXT_def_4` starts at `0x0000a1ff` and spans 158 dwords.
- `gfx10_SECT_CONTEXT_def_5` starts at `0x0000a2a0` and spans 2 dwords.
- `gfx10_SECT_CONTEXT_def_6` starts at `0x0000a2a3` and spans 1 dword.
- `gfx10_SECT_CONTEXT_def_7` starts at `0x0000a2a5` and spans 66 dwords.
- `gfx10_SECT_CONTEXT_def_8` starts at `0x0000a2f5` and spans 203 dwords.

`gfx10_cs_data[]` exposes the extent table as a single `SECT_CONTEXT` section and terminates with `SECT_NONE`.

## Control Flow

There is no executable control flow in this header. Runtime users are expected to iterate `gfx10_cs_data[]`, find the `SECT_CONTEXT` entry, then iterate `gfx10_SECT_CONTEXT_defs[]` until the zero sentinel. For each extent, the consumer can emit a packet or program registers starting at the supplied base address for the supplied dword count.

The ordering of arrays and extents is the control contract. The consumer depends on array element order matching sequential register addresses, including `HOLE` entries, so offsets stay aligned with the hardware register map.

## Dependencies

The header depends on types and enum constants defined by its includer: `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE`. It also assumes the AMDGPU register naming in comments matches the GFX10 register map, but those comments are not compiled symbols.

The data uses plain `unsigned int`, so no local include is needed for fixed-width typedefs.

## Integration Points

This file integrates with the graphics clear-state path for GFX10 ASICs. It is selected by architecture-specific GFX code that needs a table-driven context reset image, alongside sibling headers for SI, VI, GFX9, GFX11, and GFX12.

The integration boundary is the `gfx10_cs_data` symbol. Any includer must include this header in exactly the translation unit where a `static const` copy is desired, and must provide the descriptor definitions before inclusion.

## Risks

The main risk is register-map drift. If a register is added, removed, or re-addressed and the extent sizes or `HOLE` placeholders are not updated in lockstep, every subsequent value in that extent can be written to the wrong register.

Because the header lacks include guards, multiple inclusion in the same translation unit would redefine the static symbols. It relies on disciplined inclusion by the owning GFX implementation.

The data is hardware-sensitive. Seemingly harmless changes to zeros, nonzero defaults, extent bases, or counts can affect rendering state initialization, hangs, or state leakage across jobs.

## Test And Build Signals

Build signals include successful compilation of the GFX10 implementation that includes this header, with `struct cs_extent_def`, `struct cs_section_def`, and section enum names visible. Redefinition errors would indicate accidental repeated inclusion.

Runtime signals are indirect: successful GFX10 driver probe, command processor bring-up, clear-state programming, ring tests, and graphics workloads that rely on clean context defaults. Hardware validation should watch for command stream faults, GPU hangs, rendering corruption, or failures that appear immediately after context initialization.
