# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pps_regs.h

## Purpose
`intel_pps_regs.h` defines MMIO register addresses and bit fields for Intel panel power sequencing registers. It provides the register map used by `intel_pps.c` to program panel power, VDD, backlight enable, panel timing delays, port selection, and power-cycle timing.

## Important APIs and Data Structures
- Base addresses are `PPS_BASE`, `VLV_PPS_BASE`, and `PCH_PPS_BASE`.
- `_MMIO_PPS(display, pps_idx, reg)` derives a PPS register address from `display->pps.mmio_base`, the canonical PPS base, and the sequencer index.
- Register macros are `PP_STATUS(display, pps_idx)`, `PP_CONTROL(display, pps_idx)`, `PP_ON_DELAYS(display, pps_idx)`, `PP_OFF_DELAYS(display, pps_idx)`, and `PP_DIVISOR(display, pps_idx)`.
- `PP_STATUS` fields include `PP_ON`, `PP_READY`, `PP_SEQUENCE_MASK`, sequence values, `PP_CYCLE_DELAY_ACTIVE`, and `PP_SEQUENCE_STATE_*` values.
- `PP_CONTROL` fields include `PANEL_UNLOCK_MASK`, `PANEL_UNLOCK_REGS`, `BXT_POWER_CYCLE_DELAY_MASK`, `EDP_FORCE_VDD`, `EDP_BLC_ENABLE`, `PANEL_POWER_RESET`, and `PANEL_POWER_ON`.
- Delay and selector fields include `PANEL_PORT_SELECT_MASK`, `PANEL_PORT_SELECT_*`, `PANEL_PORT_SELECT_VLV(port)`, `PANEL_POWER_UP_DELAY_MASK`, `PANEL_LIGHT_ON_DELAY_MASK`, `PANEL_POWER_DOWN_DELAY_MASK`, `PANEL_LIGHT_OFF_DELAY_MASK`, `PP_REFERENCE_DIVIDER_MASK`, and `PANEL_POWER_CYCLE_DELAY_MASK`.

## Control Flow
The macros are passive definitions, but they determine how PPS code reads state and builds register writes. `PP_STATUS` is polled for panel on/off/cycle idle states. `PP_CONTROL` is modified to force VDD, enable backlight, power the panel, release reset, unlock legacy registers, or store BXT-style cycle delay. `PP_ON_DELAYS` and `PP_OFF_DELAYS` receive packed timing values and platform port-select fields. `PP_DIVISOR` receives the reference divider and legacy cycle delay on platforms where that register is valid.

## Dependencies
The header depends on `intel_display_reg_defs.h` for `i915_reg_t`, `_MMIO()`, `REG_BIT()`, `REG_GENMASK()`, and `REG_FIELD_PREP()`. It assumes `display->pps.mmio_base` has been initialized by PPS setup before register macros are used.

## Integration Points
- `intel_pps.c` uses every register macro and field for panel sequencing.
- Platform setup chooses between CPU, VLV, and PCH PPS bases before these macros are evaluated.
- Debug and assertion code reads these registers to report PPS timing and lock state.
- Port-selection fields integrate with LVDS/DP port detection and VLV pipe sequencer selection.

## Risks
The address macro subtracts the canonical `PPS_BASE` from the chosen MMIO base; an incorrect `display->pps.mmio_base` shifts every PPS register. BXT/GLK and newer PCH platforms store power-cycle delay in `PP_CONTROL`, while older platforms use `PP_DIVISOR`; using the wrong field would corrupt control bits or timing. Register unlock bits share the control register with live power bits, so read-modify-write discipline is required. Status sequence fields are mask/value pairs; polling the wrong mask can falsely report idle or timeout.

## Test and Build Signals
Build signals are basic macro expansion through `intel_pps.c`. Runtime signals include successful PPS register programming logs, panel status polling reaching expected `PP_SEQUENCE_STATE_*` values, correct backlight/VDD bits in debug output, and working panel timing readout across CPU, VLV, and PCH PPS base selections.
