# Research: sources/linux/drivers/gpu/drm/radeon/si_blit_shaders.h

## Purpose

`si_blit_shaders.h` provides the default Southern Islands graphics context state used during CP startup. Despite the file name, this header is a static PM4/register-state payload rather than executable shader source. `si.c` emits the array into the graphics ring while building the clear context state in `si_cp_start`.

## Important APIs and Data Structures

- `si_default_state[]` is a `static const u32` array containing packetized register writes. The stream programs depth, stencil, clip/scissor, viewport, color blend, shader, primitive, multisample, raster, and vertex reuse state.
- `si_default_size` is `ARRAY_SIZE(si_default_state)` and gives the number of dwords that must be reserved/emitted by the ring writer.
- The payload uses raw PM4 packet headers such as `0xc0066900`, followed by register offsets and data values. Inline comments name many target registers, including `DB_RENDER_CONTROL`, `PA_SC_CLIPRECT_RULE`, `CB_TARGET_MASK`, `CP_RINGID`, `CP_VMID`, `VGT_MAX_VTX_INDX`, `CB_COLOR_CONTROL`, `PA_CL_CLIP_CNTL`, `VGT_SHADER_STAGES_EN`, `DB_ALPHA_TO_MASK`, and `PA_SC_AA_MASK_X0Y0_X1Y0`.

## Control Flow

- The header has no functions. Its include guard `SI_BLIT_SHADERS_H` prevents duplicate definitions.
- At CP startup, `si.c` writes `PACKET3_PREAMBLE_BEGIN_CLEAR_STATE`, loops from `0` to `si_default_size`, writes each `si_default_state` dword to the ring, then writes `PACKET3_PREAMBLE_END_CLEAR_STATE` and a `PACKET3_CLEAR_STATE`.
- The array is therefore part of initialization control flow even though the file itself has no branches.

## Dependencies

- The header depends on the including file having definitions for `u32` and `ARRAY_SIZE`.
- It is included by `si.c`, which provides the ring emission context and PM4 packet framing around the array.
- The register names in comments correspond to SI graphics context registers, but the payload stores raw values and does not include register macro headers directly.

## Integration Points

- `si_cp_start` is the direct consumer. It reserves `si_default_size + 10` ring dwords, emits the clear-state preamble, copies this payload, ends the preamble, and then activates clear state.
- The state stream interacts with later CP and draw/compute submissions by defining the baseline graphics context after ring startup.
- It complements the RLC clear-state buffer generated in `si.c`; both are ways to restore or initialize graphics context state, but this header is the immediate CP startup payload.

## Risks

- The array is raw packet data, so a single incorrect dword can desynchronize PM4 parsing or program the wrong register.
- `si_default_size` must match the actual array length. The `ARRAY_SIZE` expression protects this from manual count drift.
- The payload assumes SI packet and register layouts. Reusing it for a different ASIC generation would be risky unless the register map is compatible.
- Comments document intended registers, but they are not checked by the compiler. The raw offset/value sequence remains the source of truth.
- Endianness is handled by ring-writing code in the consumer path, not by this static array.

## Test and Build Signals

- Build signals are successful compilation where `u32` and `ARRAY_SIZE` are available before this header is included.
- Runtime signals include successful `si_cp_start`, successful GFX ring test after CP resume, and absence of PM4 parser faults during clear-state programming.
- Regressions would likely appear as CP startup failure, graphics ring lockups, invalid packet processing, bad default render state, or early GPU reset after initialization.
- There are no direct unit tests for this data table; validation depends on kernel build coverage and hardware ring-start smoke tests.
