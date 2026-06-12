# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/clearstate_gfx12.h

## Purpose

`clearstate_gfx12.h` defines the GFX12 clear-state context data for AMDGPU. Unlike the older GFX clear-state headers, this file is compact and contains only a small set of GFX12 context-register ranges, primarily viewport, clip, HiZ/HiS, binner, and color-buffer memory metadata defaults.

The file is data-only. It does not issue register writes itself; it exposes arrays and descriptor tables that a clear-state consumer can traverse.

## Important APIs And Data Structures

The file is protected by `__CLEARSTATE_GFX12_H_` and declares six `static const unsigned int gfx12_SECT_CONTEXT_def_N[]` arrays:

- `gfx12_SECT_CONTEXT_def_1` contains viewport and memory temporal/spec-read defaults.
- `gfx12_SECT_CONTEXT_def_2` contains near clip and rate-control defaults.
- `gfx12_SECT_CONTEXT_def_3` contains `mmCP_PERFMON_CNTX_CNTL`.
- `gfx12_SECT_CONTEXT_def_4` contains reserved context registers and clip-rectangle extension registers.
- `gfx12_SECT_CONTEXT_def_5` contains HiZ/HiS, binner timeout/limit, and HiSZ control defaults.
- `gfx12_SECT_CONTEXT_def_6` contains `mmCB_MEM0_INFO` through `mmCB_MEM7_INFO`.

`gfx12_SECT_CONTEXT_defs[]` maps those arrays to six extents:

- Base `0x0000a03e`, count 34.
- Base `0x0000a0cc`, count 2.
- Base `0x0000a0d8`, count 1.
- Base `0x0000a0db`, count 6.
- Base `0x0000a2e5`, count 11.
- Base `0x0000a3c0`, count 8.

`gfx12_cs_data[]` exposes the extents as one `SECT_CONTEXT` section and ends with `SECT_NONE`.

## Control Flow

There is no executable control flow. The table consumer is expected to walk `gfx12_cs_data[]`, then `gfx12_SECT_CONTEXT_defs[]`, programming each extent from its corresponding array until the `{ 0, 0, 0 }` sentinel.

The descriptor counts are small enough that each extent maps directly to a clearly named group of commented registers. Sequential order remains important because no per-entry register address is stored.

## Dependencies

The includer must provide `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE`. The `mm...` register names in comments document intended hardware targets but are not compiled identifiers.

The header uses plain `unsigned int` and has no local includes.

## Integration Points

The integration symbol is `gfx12_cs_data`, selected by GFX12 AMDGPU code when a clear-state image is needed. It fits the same descriptor interface used by previous architecture clear-state headers, allowing the common clear-state emitter to operate on architecture-specific data.

The table also documents which context defaults changed substantially for GFX12: older large DB/CB state dumps are replaced here by targeted ranges.

## Risks

The compactness of this table means omissions are possible if the hardware clear-state requirements are broader than the listed extents. Conversely, adding older-generation registers without validating GFX12 addresses could program invalid ranges.

The arrays and descriptor counts must remain synchronized. A count mismatch can either omit intended defaults or cause the consumer to read unrelated static data.

Because the comments use `mm` register names but the descriptors use numeric bases, manual review is needed to ensure the numeric bases still match the current GFX12 register map.

## Test And Build Signals

Build signals are successful compilation of the GFX12 implementation with the descriptor types and section enums visible. The include guard should avoid duplicate static definitions on repeated inclusion.

Runtime signals include successful GFX12 initialization, command submission, context switching, and workloads that touch viewport/scissor setup, HiZ/HiS paths, binning, and color-buffer memory metadata. Suspect failures include register programming faults, hangs during clear-state emission, or rendering corruption tied to depth or color state.
