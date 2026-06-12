# Research: sources/linux/drivers/gpu/drm/i915/display/intel_tv.c

## Purpose
Implements integrated legacy TV encoder support for i915. It defines TV timing/filter/color tables, exposes connector modes and properties, computes pipe configuration with TV scaling/margins, programs TV encoder registers, detects Composite/S-Video/Component cabling through DAC sense, and initializes the TV connector/encoder when hardware and BIOS indicate support.

## Important APIs/Data Structures
- `struct intel_tv` wraps `struct intel_encoder` and stores detected connector type.
- `struct tv_mode` describes legacy TV standards: clock, refresh, oversampling, sync/blank/burst timing, subcarrier DDA, PAL/NTSC/component color data, and filter tables.
- `struct intel_tv_connector_state` extends connector state with adjusted vertical margins and `bypass_vfilter`.
- Main encoder callbacks: `intel_tv_compute_config()`, `intel_tv_get_config()`, `intel_tv_pre_enable()`, `intel_enable_tv()`, `intel_disable_tv()`, and `intel_tv_get_hw_state()`.
- Connector callbacks: detect, mode validation, mode listing, atomic check, and state duplication.

## Control Flow
`intel_tv_init()` first checks fuse state, BIOS presence, and DAC register sanity. If present, it allocates a connector and TV encoder, wires encoder/helper callbacks, attaches TV properties, and exposes a polling S-Video connector.

Modes are generated from `tv_modes` and scaled to common input resolutions. `intel_tv_compute_config()` chooses the legacy TV format from connector state, forces RGB 8 bpc, computes the DPLL clock, converts TV timings to a DRM adjusted mode, applies margin scaling, and sets special scanline-counter mode flags for i965gm. Atomic property changes to format or margins force a modeset.

During pre-enable, the code selects output type, video levels, CSC matrix, burst behavior, oversampling, and sync flags; then it writes timing registers, subcarrier registers, CSC, color controls, filter tables, window position/size, DAC state, and final `TV_CTL`. Enable/disable toggles `TV_ENC_ENABLE`. Forced detection borrows a pipe, programs TV test mode and DAC sense bits, waits for vblank, decodes A/B/C sense pins, restores registers, and updates connector type and format.

## Dependencies
- DRM connector, encoder, mode, EDID, probe, and atomic helpers.
- Local display pieces: connector allocation/registration, CRTC handling, DPLL computation, IRQ/pipestat control, load-detect pipe borrowing, hotplug, and TV register definitions.
- Static register tables and hardware-specific timing constants in this file plus `intel_tv_regs.h`.

## Integration Points
- Adds an `INTEL_OUTPUT_TVOUT` encoder and a legacy TV connector to DRM mode_config.
- Uses DPLL code to compute port clock and CRTC timing constants.
- Shares vblank behavior with `intel_vblank.c` through `I915_MODE_FLAG_USE_SCANLINE_COUNTER` for problematic i965gm TV output.
- Detection interacts with hotplug/pipestat interrupt masking to avoid recursive load-detect behavior.
- Userspace controls format and margins through DRM legacy TV properties.

## Risks
- Much of the encoder programming is table-driven hardware state; wrong constants can produce unusable analog output without obvious software errors.
- Detection temporarily rewrites `TV_CTL` and `TV_DAC`; failure to restore or wait for vblank can disturb active output.
- TV scanline behavior is nonstandard, especially margins and i965gm counter limitations, so timestamping and vblank waits are fragile.
- Gen3 cannot vertically scale wide sources in some cases, and 1080p50/60 modes are filtered out by display generation.
- Connector state duplication must preserve the extended TV state, or atomic commits can lose margin/filter decisions.

## Test/Build Signals
- Build failures catch callback prototype drift and missing register/property macros.
- Runtime signals include connector polling results, forced detect type logs, mode validation failures, and visible analog output timing/color.
- Useful tests include each connector type, margin property changes forcing modesets, mode generation for SD/HD formats, gen3 wide-source rejection, suspend/resume state readout, and i965gm scanline-counter behavior.
