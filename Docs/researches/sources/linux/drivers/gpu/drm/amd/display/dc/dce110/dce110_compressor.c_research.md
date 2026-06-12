# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_compressor.c

## Purpose
- Implements the DCE110 frame buffer compression compressor backend.
- Programs FBC enablement, power-up defaults, compressed surface address/pitch, invalidation triggers, hardware-state queries, and line-buffer reset after disable.

## Important APIs/Data Structures
- `dce110_compressor_funcs` exposes compressor callbacks for power-up, enable, disable, invalidation triggers, surface address/pitch, and hardware enabled-state query.
- `reg_offsets[]` maps CRTC/DCP/DMIF instance indices to per-pipe register offsets for up to three instances.
- `struct dce110_compressor` embeds the generic `struct compressor` and stores the current register offset selection.
- `struct compr_addr_and_pitch_params` supplies target instance and source view width for compressed-surface programming.
- Helpers include `align_to_chunks_number_per_line()`, `reset_lb_on_vblank()`, and `wait_for_fbc_state_changed()`.

## Control Flow
- Construction initializes compressor options, memory/bus fields, attached instance state, and installs the function table.
- `dce110_compressor_power_up_fbc()` enables global FBC hardware, configures coherency, compression modes, RGB08 support, minimum compression ratio, and indirect lookup defaults.
- `dce110_compressor_enable_fbc()` checks support and current hardware state, selects the source CRTC, toggles compression due to a hardware bug, configures FBC misc invalidation/error behavior, enables compression, and waits for hardware status.
- `dce110_compressor_disable_fbc()` disables compression if active, clears software attached state, waits for hardware status, then resets the attached line buffer on vblank for DCE100/110 behavior.
- `dce110_compressor_program_compressed_surface_address_and_pitch()` writes high/low compressed-surface address registers and calculates pitch from source width and compression ratio.
- Invalidation trigger programming disables region hit events and writes the selected force-clear mask.

## Dependencies
- Includes DCE 11.0 and GMC 8.2 register definition/mask headers, `dm_services.h`, `include/logger_interface.h`, and `dce110_compressor.h`.
- Uses low-level `dm_read_reg()`, `dm_write_reg()`, `set_reg_field_value()`, `get_reg_field_value()`, `udelay()`, and logging helpers.
- Depends on generic compressor definitions from `../inc/compressor.h` through the header.

## Integration Points
- Instantiated by DCE110 resource code and exposed through the generic compressor interface.
- Coordinates FBC state with CRTC instance selection, compressed buffer address allocation, and display memory/compression policy.
- `dce110/Makefile` includes this object in the AMD display build.

## Risks
- Register offsets are indexed by `params->inst`/CRTC instance; out-of-range instances would select invalid offsets.
- FBC enablement includes a hardware-bug toggle sequence and status polling; changes in order can leave compression stuck or disabled.
- Pitch calculation assumes DCE11 1:1 minimum compression ratio and 256-pixel chunk alignment.
- `reset_lb_on_vblank()` busy-waits up to 100 ms for frame count movement and logs if the CRTC does not advance.
- Header declares LPT functions that are not implemented in this file, so callers must rely on the installed function table rather than direct calls unless definitions exist elsewhere.

## Test/Build Signals
- Build success confirms register names, field masks, and compressor callback signatures are valid.
- Runtime signals include FBC status changing after enable/disable, correct attached controller tracking, valid compressed surface pitch/address, no frame-count timeout on disable, and expected invalidation behavior.
- Regression coverage should include enabling/disabling FBC on each supported CRTC instance, surface width alignment cases, FBC stop-on-flip handling, and clock-gating option changes.
