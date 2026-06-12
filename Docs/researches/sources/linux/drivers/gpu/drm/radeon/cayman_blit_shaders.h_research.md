# Research: sources/linux/drivers/gpu/drm/radeon/cayman_blit_shaders.h

## Purpose

`cayman_blit_shaders.h` provides a statically generated Cayman 3D-engine register state table used for DRM blit operations. The file exists because Evergreen/Cayman-class cards use the 3D engine to blit data, but the DRM driver does not embed the full 3D driver state generator. Instead, it ships precomputed state packets and exposes their array size.

The header contains static data only: no functions, no runtime state, and no control logic beyond include guards and an `ARRAY_SIZE`-based size constant.

## Important APIs/Data Structures

- `static const u32 cayman_default_state[]` is the central data object. It contains packetized register writes and values for depth buffer, stencil/depth clears, scissor and viewport state, VGT indices, SPI shader input/output state, color/depth control, shader program start placeholders, streamout, anti-aliasing, and vertex reuse state.
- `static const u32 cayman_default_size = ARRAY_SIZE(cayman_default_state);` exposes the table length to consumers without requiring them to recompute the array size.
- The comments embedded beside many values document the intended hardware registers, such as `DB_RENDER_CONTROL`, `PA_SC_CLIPRECT_RULE`, `CB_TARGET_MASK`, `SPI_PS_IN_CONTROL_0`, `DB_DEPTH_CONTROL`, `CB_COLOR_CONTROL`, `SQ_PGM_START_FS`, and `VGT_VERTEX_REUSE_BLOCK_CNTL`.
- The packet words, such as values beginning with `0xc0016900`, `0xc0026900`, and larger count variants, encode groups of sequential register writes for the command processor.

## Control Flow

- A consumer includes this header, emits or copies `cayman_default_state` into the GPU command stream, and uses `cayman_default_size` to know how many `u32` words to process.
- The table establishes a known baseline for blit rendering: disabled or neutral depth/stencil state, wide clip/scissor regions, color write masks enabled, shader input/output routing, primitive and rasterization defaults, and shader program start placeholders.
- The header relies on consumers to append or patch operation-specific state, such as resource addresses, dimensions, formats, and actual blit shader program pointers. This file supplies the default state block, not a complete blit command submission.

## Dependencies

- The header assumes `u32` and `ARRAY_SIZE` are already available from the including Radeon/kernel context.
- It has no explicit includes and is protected by `CAYMAN_BLIT_SHADERS_H`.
- It depends conceptually on Cayman/Evergreen 3D register and packet formats, but those definitions are represented here as literal precomputed words rather than symbolic register macros.

## Integration Points

- The main integration point is the Radeon DRM blit path for Cayman-class hardware, which can consume this state table instead of generating full 3D state dynamically.
- The state table integrates with the command processor packet format: command words and register offsets are already encoded in the array.
- Shader setup integration is partial. The table includes shader-related register defaults and program start placeholders, while actual shader code and relocatable GPU addresses must be supplied elsewhere by the blit implementation.

## Risks

- The table is hand-generated static hardware state. Any incorrect packet count, register offset, ordering, or value can break blits or corrupt unrelated GPU state.
- Because most values are literal hex constants, code review requires hardware knowledge or comparison with known-good state rather than ordinary type checking.
- `cayman_default_size` is declared as `static const u32`; this works for C consumers but each translation unit including the header gets its own internal copy of the table and size.
- The header has no compile-time validation that packet counts match the number of following data words.
- The broad scissor/clip values and zeroed shader/program fields are defaults only; consumers must still provide operation-specific state before drawing.

## Test/Build Signals

- Build signal: any consumer must provide `u32` and `ARRAY_SIZE` definitions before including this header.
- Command-stream signal: blit setup should emit exactly `cayman_default_size` words from `cayman_default_state` before any required dynamic state.
- Runtime signal: successful Cayman blits without GPU faults, hangs, or rendering corruption are the primary validation of the static state table.
- Debug signal: if blits fail only on Cayman while surrounding DPM or memory code is healthy, this table's packet layout and state values are a focused place to inspect.
