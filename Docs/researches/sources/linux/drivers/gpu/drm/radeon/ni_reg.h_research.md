# Research: sources/linux/drivers/gpu/drm/radeon/ni_reg.h

## Purpose

`ni_reg.h` defines Northern Islands DCE5 display register offsets and bitfield helper macros used by display/color and digital encoder programming. It is a register-definition header rather than an implementation file.

## Important APIs/Data Structures

- Color pipeline registers include `NI_INPUT_GAMMA_CONTROL`, `NI_PRESCALE_GRPH_CONTROL`, `NI_PRESCALE_OVL_CONTROL`, `NI_INPUT_CSC_CONTROL`, `NI_OUTPUT_CSC_CONTROL`, `NI_DEGAMMA_CONTROL`, `NI_GAMUT_REMAP_CONTROL`, and `NI_REGAMMA_CONTROL`.
- Macros encode gamma, prescale, CSC, degamma, gamut remap, and regamma modes for graphics, overlay, icon, and cursor paths.
- DisplayPort MST/MSE definitions include link timing, misc control, rate control/update, slot allocation table registers, and keepout/update masks.
- Digital encoder definitions include `NI_DIG_BE_CNTL`, `NI_DIG_FE_CNTL`, front-end/backend source selection, encoder mode selection, HPD selection, dual-link, swap, and symbol-clock controls.
- There are no C structs or functions.

## Control Flow

This header contributes no runtime control flow. Consumers include it to compose register values before MMIO writes. The macros are pure constant or shift/mask expressions.

## Dependencies

The file has only an include guard and register macro definitions. It assumes consumers provide the MMIO read/write layer and understand which DCE5 register block instance is being targeted.

## Integration Points

- Included by `ni.c`, which uses NI-specific register definitions alongside broader `nid.h` register definitions.
- Intended for display code paths that program gamma/CSC/gamut/regamma, DisplayPort MSE/MST state, and DIG front-end/back-end routing for Northern Islands hardware.

## Risks

- Several bitfield macros use an `x` parameter style; callers must pass valid values within the documented mask width.
- Register offsets are raw constants; using them on the wrong ASIC generation or register instance can program unrelated hardware.
- Mode constants are tightly coupled to DCE5 hardware encoding and should not be generalized across generations without checking definitions.

## Test/Build Signals

- Compile success confirms macro syntax and include-guard behavior.
- Runtime signals are indirect: correct display color processing, DP MSE/MST behavior, DIG routing, HPD selection, and absence of display register programming faults on NI hardware.
