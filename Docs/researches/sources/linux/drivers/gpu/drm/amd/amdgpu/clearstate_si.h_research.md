# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/clearstate_si.h

## Purpose

`clearstate_si.h` provides the Southern Islands clear-state context register image for AMDGPU. It is an architecture-specific data table used to restore predictable graphics context state on SI-class hardware.

The table covers depth, scissor/window, clip/viewport, shader/geometry, and color-buffer register defaults. It predates later GFX naming and uses `u32` arrays rather than `unsigned int`.

## Important APIs And Data Structures

The file defines seven `static const u32 si_SECT_CONTEXT_def_N[]` arrays. Values are mostly zero defaults, with nonzero defaults for bounds such as `PA_SC_SCREEN_SCISSOR_BR`, `PA_SC_WINDOW_SCISSOR_TL`, `PA_SC_WINDOW_SCISSOR_BR`, and `PA_SC_CLIPRECT_RULE`.

`si_SECT_CONTEXT_defs[]` maps arrays to register extents:

- `si_SECT_CONTEXT_def_1` starts at `0x0000a000` and spans 212 dwords.
- `si_SECT_CONTEXT_def_2` starts at `0x0000a0d8` and spans 272 dwords.
- `si_SECT_CONTEXT_def_3` starts at `0x0000a1f5` and spans 6 dwords.
- `si_SECT_CONTEXT_def_4` starts at `0x0000a200` and spans 157 dwords.
- `si_SECT_CONTEXT_def_5` starts at `0x0000a2a1` and spans 1 dword.
- `si_SECT_CONTEXT_def_6` starts at `0x0000a2a3` and spans 1 dword.
- `si_SECT_CONTEXT_def_7` starts at `0x0000a2a5` and spans 233 dwords.

`si_cs_data[]` exports one `SECT_CONTEXT` section and uses `NULL` in its sentinels.

## Control Flow

There is no executable logic. The runtime clear-state emitter walks `si_cs_data[]`, then `si_SECT_CONTEXT_defs[]`, emitting each descriptor's base/count range from the corresponding dword array.

Array order and descriptor order are the effective control flow. Each `HOLE` entry keeps subsequent data aligned with its target register address.

## Dependencies

The file depends on `u32`, `NULL`, `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE` being defined by the including source. It has no local include guard or include directives.

Register names appear only in comments, so the compiler cannot catch mismatches between comments and numeric bases.

## Integration Points

`si_cs_data` is consumed by the SI graphics path in AMDGPU when programming clear-state data. It uses the same section/extent interface as the VI and later GFX clear-state headers, but its symbol names and register coverage are SI-specific.

Because symbols are `static const`, this header is designed to be included by the implementation that needs it rather than linked from another object.

## Risks

The lack of an include guard makes duplicate inclusion unsafe within a single translation unit.

The use of `NULL` requires an inclusion context where `NULL` is available. Most kernel C files provide that indirectly, but the header itself does not.

Register alignment is fragile. SI color-buffer entries include repeated per-target blocks with holes where newer hardware later has DCC fields; editing holes or counts can shift values onto the wrong registers.

## Test And Build Signals

Build signals include successful compilation of the SI clear-state consumer with `u32`, descriptor types, and section constants in scope. Duplicate inclusion would surface as static redefinition errors.

Runtime signals include SI device initialization, graphics ring tests, and rendering workloads that cover depth/stencil, scissor/clip, shader state, and multiple color targets. Regressions are likely to appear as ring test failures, GPU hangs, or render corruption on SI hardware.
