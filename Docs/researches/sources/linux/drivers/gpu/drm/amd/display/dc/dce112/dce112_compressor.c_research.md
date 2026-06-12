# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c

## Purpose
This file implements DCE11.2 frame-buffer compression and low-power tiling controls. It powers/configures FBC, enables/disables compression, programs compressed surface address and pitch, controls LPT, sets invalidation triggers, and manages compressor object lifetime.

## Important APIs and Data Structures
- Exports `dce112_compressor_create()`, `dce112_compressor_construct()`, and `dce112_compressor_destroy()`.
- Exports FBC APIs: power up, enable, disable, hardware enabled query, invalidation triggers, and compressed surface address/pitch programming.
- Exports LPT APIs: enable, disable, program control, and hardware enabled query.
- Uses `struct dce112_compressor`, `struct compressor`, `struct dce112_compressor_reg_offsets`, and `struct compr_addr_and_pitch_params`.
- Defines per-pipe DCP/DMIF offsets and `enum fbc_idle_force` invalidation bits.

## Control Flow
Construction initializes support flags, context, memory/panel fields, and embedded panel size from BIOS. Create allocates with `kzalloc_obj()` and returns the embedded base compressor. Destroy frees the wrapper and nulls the caller pointer.

FBC power-up disables graph compression, enables the FBC block, selects coherency/compression modes, sets a 1:1 minimum compression ratio, and initializes indirect LUT registers. Enabling FBC checks support, dummy backend, current hardware state, and embedded-panel bounds; it may enable LPT first, selects the source instance, updates software state, toggles compression for a hardware bug workaround, then waits for status. Disabling clears compression, resets software state, disables LPT if supported, and waits for status.

LPT programming maps memory topology to register fields, computes alignment and rows per channel, and writes `LOW_POWER_TILING_CONTROL`. Compressed-surface programming clears address registers, aligns the low address for LPT, writes high then low address, computes chunk-aligned pitch, and writes `GRPH_COMPRESS_PITCH`.

## Dependencies
- DCE11.2 display registers, GMC 8.1 registers, and shared bitfield helpers.
- BIOS embedded-panel query through `ctx->dc_bios`.
- Base compressor contract from `../inc/compressor.h`.

## Integration Points
- Included in the DCE112 build by the local Makefile.
- Used by resource and power-management paths that decide whether FBC/LPT is supported for a stream.
- Interacts with DCP and DMIF pipe offsets based on the attached display instance.

## Risks
- The visible constructor sets `LPT_SUPPORT` based on `memory_bus_width` before assigning it from `ctx->asic_id.vram_width`, which may make the one-channel check ineffective.
- The visible source contains duplicate tokens in several places, including FBC hardware query and LPT comments, which are build-risk signals.
- Only three register-offset entries are present; instances outside 0-2 would index out of bounds if passed to enable.
- Wait for FBC state has a short fixed poll count and only logs on timeout.
- LPT topology fields default to zero unless populated elsewhere before programming.

## Test and Build Signals
- Build signal is successful compilation through `dce112/Makefile`.
- Runtime validation should cover FBC power-up, enable/disable status transitions, LPT enable/disable, compressed surface address alignment, pitch calculation, and invalidation trigger programming.
- No tests were run for this research pass.
