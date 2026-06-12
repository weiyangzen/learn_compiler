# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/clearstate_gfx11.h

## Purpose

`clearstate_gfx11.h` provides the table-driven clear-state context image for AMD GFX11 hardware. It describes default values for selected context-register ranges so the graphics driver can restore a known hardware state without hard-coding individual register writes in executable logic.

The register payloads cover depth-buffer state, scissor/window state, viewport and clip state, shader/geometry context state, and color-buffer state. Compared with older clear-state headers, this version reflects GFX11-specific register names such as reserved DB registers, `DB_SPI_VRS_CENTER_LOCATION`, and FDCC color controls.

## Important APIs And Data Structures

The file is protected by `__CLEARSTATE_GFX11_H_` and defines seven `static const unsigned int gfx11_SECT_CONTEXT_def_N[]` arrays. The arrays contain literal dword values aligned to sequential register addresses; `HOLE` entries preserve offsets for unused or reserved positions.

`gfx11_SECT_CONTEXT_defs[]` is the extent descriptor table:

- `gfx11_SECT_CONTEXT_def_1` starts at `0x0000a000` and spans 215 dwords.
- `gfx11_SECT_CONTEXT_def_2` starts at `0x0000a0d8` and spans 272 dwords.
- `gfx11_SECT_CONTEXT_def_3` starts at `0x0000a1f5` and spans 4 dwords.
- `gfx11_SECT_CONTEXT_def_4` starts at `0x0000a1ff` and spans 158 dwords.
- `gfx11_SECT_CONTEXT_def_5` starts at `0x0000a2a0` and spans 2 dwords.
- `gfx11_SECT_CONTEXT_def_6` starts at `0x0000a2a3` and spans 1 dword.
- `gfx11_SECT_CONTEXT_def_7` starts at `0x0000a2a6` and spans 282 dwords.

`gfx11_cs_data[]` wraps the extent table as a `SECT_CONTEXT` section and terminates with `SECT_NONE`.

## Control Flow

This file has no functions. Its effective control flow is table traversal by the including clear-state implementation: walk `gfx11_cs_data[]`, then walk `gfx11_SECT_CONTEXT_defs[]` until the `{ 0, 0, 0 }` sentinel, programming each base/count range from the associated data pointer.

Ordering is semantically important. The arrays must stay in the same order as their descriptors, and each array must contain exactly the number of entries advertised by its descriptor.

## Dependencies

The includer must define `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE`. The header itself uses no include directives and relies on the local AMDGPU clear-state consumer to provide the surrounding type environment.

Register identifiers appear only in comments, so they document but do not enforce the relationship between values and hardware registers.

## Integration Points

The exported integration symbol is `gfx11_cs_data`, used by GFX11-specific AMDGPU code when selecting a clear-state table for the ASIC. It parallels `gfx9_cs_data`, `gfx10_cs_data`, and `gfx12_cs_data`, making the clear-state consumer architecture-neutral at the descriptor level.

Because all symbols are `static const`, this header is intended for direct inclusion into a single implementation unit rather than linking as an independent object.

## Risks

The primary risk is mismatch between descriptor counts and array sizes. A short array would cause the consumer to read past the intended initializer, while an oversized array would silently leave values unused.

Register map changes are also risky. The large final extent starting at `0x0000a2a6` covers many color-buffer entries, and misplaced `HOLE` slots can shift later color-buffer state onto the wrong registers.

The table programs low-level context defaults. Incorrect defaults can cause subtle rendering corruption, compression-state issues, or GPU hangs rather than clean compile-time failures.

## Test And Build Signals

Build validation should compile the GFX11 AMDGPU path that includes this header and confirm no descriptor type, enum, or duplicate-symbol issues. The include guard should prevent accidental duplicate inclusion within one translation unit.

Runtime validation should include GFX11 device initialization, ring tests, command submission, context switching, and rendering workloads that exercise depth, scissor, viewport, and color targets. Failures may surface as GPU faults, bad color/depth output, or hangs shortly after clear-state emission.
