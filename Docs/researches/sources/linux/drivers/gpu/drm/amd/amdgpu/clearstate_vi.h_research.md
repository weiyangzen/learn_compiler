# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/clearstate_vi.h

## Purpose

`clearstate_vi.h` contains the Volcanic Islands clear-state context register image for AMDGPU. It provides static default register payloads used to reset VI graphics context state through a generic section/extent clear-state mechanism.

The data covers DB, PA/SC, viewport/clip, shader/geometry, and CB state, including VI-era DCC-related color-buffer fields.

## Important APIs And Data Structures

The file defines seven `static const unsigned int vi_SECT_CONTEXT_def_N[]` arrays. The arrays contain ordered dword defaults, with comments identifying registers and `HOLE` entries for gaps in contiguous address ranges.

`vi_SECT_CONTEXT_defs[]` maps those arrays to context register ranges:

- `vi_SECT_CONTEXT_def_1` starts at `0x0000a000` and spans 212 dwords.
- `vi_SECT_CONTEXT_def_2` starts at `0x0000a0d6` and spans 274 dwords.
- `vi_SECT_CONTEXT_def_3` starts at `0x0000a1f5` and spans 6 dwords.
- `vi_SECT_CONTEXT_def_4` starts at `0x0000a200` and spans 157 dwords.
- `vi_SECT_CONTEXT_def_5` starts at `0x0000a2a0` and spans 2 dwords.
- `vi_SECT_CONTEXT_def_6` starts at `0x0000a2a3` and spans 1 dword.
- `vi_SECT_CONTEXT_def_7` starts at `0x0000a2a5` and spans 233 dwords.

`vi_cs_data[]` wraps the extents as a single `SECT_CONTEXT` section and terminates with `SECT_NONE`.

## Control Flow

This is a data header with no functions or branches. Control is supplied by the common clear-state consumer, which walks `vi_cs_data[]`, then each extent descriptor, and programs sequential registers from the associated array.

The descriptor count and base address define how many array entries are consumed and where they are written. The `HOLE` entries are necessary to keep later register values aligned.

## Dependencies

The includer must provide `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE`. The header uses no include guard and no local includes.

The register comments document expected VI register names but are not checked by compilation.

## Integration Points

`vi_cs_data` is the integration symbol for VI-specific clear-state programming. It fits the same descriptor contract as `si_cs_data`, `gfx9_cs_data`, and later GFX tables, allowing shared clear-state emission logic to switch only the data source.

The file is intended for direct inclusion in AMDGPU VI graphics code because its symbols are `static const`.

## Risks

No include guard means accidental multiple inclusion in one C file would break the build.

The VI table is close to SI but not identical. Copying SI changes into this file, or vice versa, can be wrong because VI has different extent bases and DCC-related CB fields.

Descriptor count errors and misplaced holes are high-impact. They can silently program wrong registers and show up as rendering corruption or GPU faults instead of immediate build failures.

## Test And Build Signals

Build signals include successful compilation of the VI graphics path with descriptor types and section constants in scope. Static redefinition errors would indicate repeated inclusion.

Runtime signals include VI probe, graphics ring tests, context-switch activity, and render workloads that exercise depth/stencil, clip/scissor, and color compression paths. Failures may appear as command processor errors, hangs, or bad color/depth output.
