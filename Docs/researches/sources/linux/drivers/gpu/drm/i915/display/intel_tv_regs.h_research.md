# Research: sources/linux/drivers/gpu/drm/i915/display/intel_tv_regs.h

## Purpose
Defines MMIO registers and bitfields for the integrated TV encoder and TV DAC. It covers encoder enable/output selection, DAC sensing and voltage controls, CSC, color levels, horizontal/vertical timing, subcarrier DDA, window positioning, filters, closed captions, and luma/chroma filter tables.

## Important APIs/Data Structures
- `TV_CTL` fields encode enable, pipe select, output type, oversampling, sync behavior, test modes, and fuse state.
- `TV_DAC` fields encode state-change enable, DAC sense results, sense control, voltage override, and DAC power/state controls.
- `TV_CSC_*`, `TV_CLR_*`, `TV_H_CTL_*`, `TV_V_CTL_*`, `TV_SC_CTL_*`, `TV_WIN_*`, `TV_FILTER_CTL_*`, `TV_CC_*`, `TV_H_LUMA()`, `TV_H_CHROMA()`, `TV_V_LUMA()`, and `TV_V_CHROMA()` define the programming surface used by `intel_tv.c`.
- Bitfields rely on `REG_BIT`, `REG_GENMASK`, `REG_FIELD_PREP`, and fixed shift/mask constants.

## Control Flow
The header has no executable control flow. `intel_tv.c` uses these macros in a fixed programming order: timing and subcarrier registers, CSC/color levels, window/filter registers, filter tables, DAC state, and final control enable.

## Dependencies
- Includes `intel_display_reg_defs.h` for MMIO and bitfield helpers.
- Encodes legacy hardware register layout at fixed offsets around `0x68000`.

## Integration Points
- `intel_tv.c` uses the macros for mode programming, load detection, state readout, and connector initialization sanity checks.
- The field masks are tied to static TV mode data and color conversion constants in `intel_tv.c`.
- TV DAC sense bits are interpreted by detection code to classify Composite, S-Video, Component, or unknown connections.

## Risks
- Incorrect masks or shifts can misprogram analog timings, color conversion, or DAC sense logic.
- Some `TV_CTL_SAVE` and `TV_DAC_SAVE` masks preserve reserved or sticky bits; changing them can lose required hardware state.
- Filter table register counts must match the loops in `intel_tv_pre_enable()`.
- Analog TV hardware is old and lightly tested, so register changes need hardware validation rather than relying on compile success.

## Test/Build Signals
- Compile checks catch missing macros but not incorrect bit encodings.
- Runtime validation is connector detection, stable TV output, correct margins/scaling, color accuracy, and successful enable/disable cycles.
- Register traces during `intel_tv_pre_enable()` are useful for comparing against expected programming sequences.
