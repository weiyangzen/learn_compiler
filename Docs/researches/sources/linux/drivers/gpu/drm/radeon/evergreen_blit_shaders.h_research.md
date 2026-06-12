# Research: sources/linux/drivers/gpu/drm/radeon/evergreen_blit_shaders.h

## Purpose

`evergreen_blit_shaders.h` provides statically generated Evergreen 3D-engine state used by the DRM driver for blit support and command-processor clear-state setup. The file exists because Evergreen hardware needs substantial 3D state for blits, but the kernel driver does not embed the full userspace 3D driver state generator.

Within the listed source subset, the key consumer is `evergreen.c`, where `evergreen_cp_start()` writes this default state into the graphics ring between `PACKET3_PREAMBLE_BEGIN_CLEAR_STATE` and `PACKET3_PREAMBLE_END_CLEAR_STATE`.

## Important APIs and Data Structures

- Header guard:
  - `EVERGREEN_BLIT_SHADERS_H` prevents duplicate inclusion.
- Static state table:
  - `static const u32 evergreen_default_state[]` is a packed sequence of PM4 packet words and register values. The table programs many baseline graphics registers, including shader, depth/stencil, color-buffer, viewport/scissor, primitive, rasterization, interpolation, streamout, blend, and VGT state.
  - Comments beside many values identify the intended hardware register, such as `SQ_LDS_ALLOC_PS`, `DB_Z_INFO`, `PA_SC_WINDOW_OFFSET`, `CB_TARGET_MASK`, `PA_SC_VPORT_SCISSOR_0_TL`, `CB_COLOR_CONTROL`, `VGT_MAX_VTX_INDX`, `VGT_VERTEX_REUSE_BLOCK_CNTL`, and shader input/output state.
- Size constant:
  - `static const u32 evergreen_default_size = ARRAY_SIZE(evergreen_default_state);` exposes the number of dwords to write when emitting the table.

The file does not define functions. It contributes static data to each translation unit that includes it.

## Control Flow

This header has no runtime branches or functions. Its data participates in control flow through inclusion in `evergreen.c`.

The relevant flow is:

1. `evergreen_cp_resume()` configures the graphics ring and calls `evergreen_cp_start()`.
2. `evergreen_cp_start()` locks enough ring space for `evergreen_default_size + 19` dwords.
3. It emits a clear-state preamble begin packet.
4. It loops over `evergreen_default_state[]` and writes every dword to the ring.
5. It emits a clear-state preamble end packet and a `PACKET3_CLEAR_STATE` command.
6. It writes a few additional constants and VGT defaults.

Because `evergreen_default_size` is derived with `ARRAY_SIZE`, the loop count stays synchronized with the table if entries are added or removed.

## Dependencies

- The including translation unit must provide:
  - The `u32` type.
  - The `ARRAY_SIZE` macro.
  - A command submission context that understands the PM4 packet words in `evergreen_default_state`.
- The table contents depend on Evergreen hardware register layout and packet encoding. Register names appear only in comments; the numeric packet/register/value dwords are the operative data.
- `evergreen.c` depends on this header for CP clear-state initialization and includes it near the top of the file.

## Integration Points

- `evergreen.c` integrates the table directly in `evergreen_cp_start()`.
- The data supports blit and default 3D state setup without calling into userspace Mesa/3D-driver state generation.
- The table complements other Evergreen initialization code that programs global graphics block registers in `evergreen_gpu_init()`. This header supplies context-state packets written through the command processor, while `evergreen_gpu_init()` writes many registers directly.

## Risks

- The table is opaque numeric hardware state. A single wrong dword can corrupt packet parsing, write the wrong register, or leave the clear state invalid.
- Comments are documentation only. If comments and values diverge, the GPU follows the values, so review must focus on packet structure and numeric encodings.
- The table assumes Evergreen-era packet/register semantics. Reusing it for a different ASIC generation without validation can program incompatible state.
- Because it is included as `static const` data, changes affect every including translation unit independently. In this subset the intended include appears to be `evergreen.c`.
- The table is used during CP startup. Failure here can make ring tests fail or leave blit/clear-state operations unreliable.

## Test and Build Signals

- Build signal: including files must compile with `u32` and `ARRAY_SIZE` defined before this header is processed.
- Ring startup signal: `evergreen_cp_start()` should successfully reserve ring space, emit all `evergreen_default_state` dwords, commit the ring, and allow `evergreen_cp_resume()` to pass the graphics ring test.
- Runtime graphics signal: command submission paths relying on clear state or DRM blits should not hang the CP, produce invalid packet errors, or trigger GPU reset.
- Review signal: any modification should verify packet lengths, register offsets, and final `evergreen_default_size` consistency with the loop in `evergreen_cp_start()`.
