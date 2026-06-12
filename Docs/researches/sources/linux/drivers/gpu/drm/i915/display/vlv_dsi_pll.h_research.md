# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_dsi_pll.h

## Purpose
`vlv_dsi_pll.h` declares the DSI PLL programming interface used by the DSI encoder. It separates VLV/CHV and BXT/GLK PLL functions while presenting a small common header to modeset code.

## Important APIs/Data Structures
- VLV/CHV declarations: compute, enable, disable, pclk readout, and clock reset functions.
- BXT/GLK declarations: compute, enable, disable, pclk readout, lock-state check, and clock reset functions.
- Assertion declarations are available under `I915`; stubs are provided otherwise.

## Control Flow
No runtime control flow exists beyond fallback inline stubs for `bxt_dsi_pll_is_enabled()` and assertion helpers when `I915` is not defined.

## Dependencies
- Includes `<linux/types.h>` for `u32`/`bool`-style types.
- Forward declares `enum port`, `struct intel_crtc_state`, `struct intel_display`, and `struct intel_encoder`.

## Integration Points
- Included by `vlv_dsi.c` for PLL compute/enable/disable/readout.
- Implemented by `vlv_dsi_pll.c`.
- Register constants are intentionally kept in `vlv_dsi_pll_regs.h`.

## Risks
- Callers must choose the platform-appropriate VLV or BXT entry point; the header does not enforce that choice.
- Non-i915 stubs report the BXT PLL as disabled, which is safe for compile isolation but not meaningful for hardware state.

## Test/Build Signals
- Header/interface mismatches are caught by compiling `vlv_dsi.c` and `vlv_dsi_pll.c`.
- Functional signal comes from PLL lock/readout paths in DSI modeset tests.
