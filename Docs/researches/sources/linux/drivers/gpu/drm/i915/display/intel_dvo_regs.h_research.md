# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dvo_regs.h

## Purpose
`intel_dvo_regs.h` defines DVO output control and source-dimension MMIO registers plus their bit fields.

## Important APIs/data structures
The core macros are `DVO(port)` and `DVO_SRCDIM(port)`, with base offsets for DVOA/DVOB/DVOC. Bit definitions cover enable, pipe select, pipe stall modes, interrupt selection, preserved bits, VGA sync, data order, sync disable/tristate, border, active data order, sync polarity, blank polarity, and SDG-specific output/source-size controls. Source-dimension fields encode horizontal and vertical sizes.

## Control flow
There is no executable flow. `intel_dvo.c` reads `DVO(port)` for hardware state/config, writes `DVO_SRCDIM(port)` during pre-enable, and sets/clears `DVO_ENABLE` during enable/disable.

## Dependencies
The header depends on `intel_display_reg_defs.h` for MMIO and bitfield helpers.

## Integration points
These definitions are the hardware layer for the DVO encoder implementation. Pipe selection and sync polarity bits are reflected into and out of `intel_crtc_state`.

## Risks
Wrong field masks would program the wrong pipe, polarity, or source size. The register map is legacy and port-indexed; users must call `assert_port_valid()` or otherwise ensure the port is DVO-capable.

## Test/build signals
Build signals come from successful macro use in `intel_dvo.c`. Runtime signals include correct DVO enable state readout, sync polarity in adjusted modes, and expected source dimensions at bridge input.
