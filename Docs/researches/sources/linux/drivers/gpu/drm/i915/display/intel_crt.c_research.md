# Research: sources/linux/drivers/gpu/drm/i915/display/intel_crt.c

## Purpose
`intel_crt.c` implements the i915 analog VGA/CRT encoder and connector path. It handles ADPA register programming, DPMS, mode validation, atomic configuration, PCH/FDI/DDI sequencing for CRT, hotplug/DDC/load detection, EDID mode probing, DMI quirks, reset, and connector/encoder creation.

## Important APIs/Data Structures
- `struct intel_crt` wraps `struct intel_encoder`, tracks `force_hotplug_required`, and stores the chosen `adpa_reg`.
- Public APIs are `intel_crt_port_enabled()`, `intel_crt_reset()`, and `intel_crt_init()`.
- ADPA hotplug programming uses `ADPA_HOTPLUG_BITS` and `ADPA_HOTPLUG_MASK`.
- Encoder hooks include hardware state/config readout, compute config, enable/disable/post-disable, DDI/PCH clock operations, and reset.
- Connector callbacks use `intel_crt_detect()`, `intel_crt_mode_valid()`, and `intel_crt_get_modes()`.

## Control Flow
- `intel_crt_init()` chooses `ADPA`, `PCH_ADPA`, or `VLV_ADPA`, probes whether the DAC enable bit can stick, allocates CRT and connector objects, initializes DRM connector/encoder objects, attaches them, selects pipe masks and hotplug polling, installs generation-specific encoder hooks, stores LPT FDI polarity/link reversal state, and resets ADPA hotplug bits.
- DPMS programming builds an ADPA value from sync polarity, pipe selection, hotplug bits, and requested DPMS mode, then writes it to the ADPA register.
- HSW/LPT paths use DDI/FDI/PCH sequencing: pre-PLL disables underrun reporting, pre-enable trains FDI and enables transcoder clock, enable turns on transcoder/PCH/vblank/DPMS, disable and post-disable reverse the sequence.
- Detection first checks display access and DMI quirks, then uses hotplug where trustworthy, DDC EDID with analog/digital filtering, and optionally load-detect on old platforms or test mode.
- Load detection temporarily changes border color/blanking or forces border display, samples VGA sense, then restores state.
- `intel_crt_get_modes()` obtains EDID modes via CRT-specific DDC retry logic and has a G4X fallback to a digital-port DDC adapter for DVI-I-to-VGA cases.

## Dependencies
- Uses DRM connector/encoder/EDID/probe helpers, Linux DMI/I2C/slab, VGA I/O helpers, and many i915 display subsystems: connector helpers, CRTC helpers, DDI, FDI, PCH, FIFO underrun, GMBUS, hotplug, load detect, link bandwidth, panel fitter, PCH refclk, and VGA access.
- Register definitions come from `intel_crt_regs.h`, `intel_display_regs.h`, and `intel_fdi_regs.h`.

## Integration Points
- Registered as a VGA connector and DAC encoder when CRT hardware appears available.
- Participates in atomic modeset through encoder hooks and CRTC state fields such as `has_pch_encoder`, `pipe_bpp`, `output_format`, `port_clock`, and `enhanced_framing`.
- Uses generic connector helpers from `intel_connector.c` for allocation, attach, register/unregister, destroy, and hardware-state forwarding.
- Interacts with hotplug interrupt code and load-detect pipe reservation.

## Risks
- CRT detection is historically unreliable; code has DMI exclusions, HPD/DDC/load-detect fallbacks, and platform-specific trigger handling.
- Load detection can flicker and temporarily changes timing/border registers.
- HSW/LPT CRT depends on strict FDI/PCH/DDI ordering and underrun reporting suppression to avoid false underruns or broken output.
- DAC fused-off detection writes ADPA speculatively; incorrect assumptions could hide a valid CRT or expose a dead one.
- EDID on DVI-I shared DDC must reject digital panels to avoid claiming the wrong connector.

## Test/Build Signals
- Build coverage must include both I915-enabled paths and generation-specific hook signatures.
- Runtime signals include DRM debug logs for hotplug, DDC, force trigger timeouts, load detect, DMI skip, and LPT bpp constraints.
- Tests should cover mode validation clock limits, hotplug versus polling, EDID analog/digital discrimination, DPMS state transitions, HSW/PCH enable-disable, and reset hotplug programming.
