# Research: sources/linux/include/dt-bindings/pinctrl/omap.h

## Purpose

This header defines OMAP pinctrl binding constants for pad mux mode selection, pull/input/off-mode bits, and helper macros that translate physical padconf addresses into the offsets used by device trees. It supports OMAP2/3/4/5, AM33xx, DM814x, and DM816x-style pinctrl descriptions.

## Important APIs/Data Structures

- Mux mode constants `MUX_MODE0` through `MUX_MODE7` identify alternate functions for a pad.
- Bitfield constants such as `PULL_ENA`, `PULL_UP`, `INPUT_EN`, `OFF_EN`, `OFFOUT_EN`, `OFFOUT_VAL`, `OFF_PULL_EN`, `OFF_PULL_UP`, `WAKEUP_EN`, and `WAKEUP_EVENT` describe pad configuration bits.
- Composite active-state macros include `PIN_OUTPUT`, `PIN_OUTPUT_PULLUP`, `PIN_OUTPUT_PULLDOWN`, `PIN_INPUT`, `PIN_INPUT_PULLUP`, and `PIN_INPUT_PULLDOWN`.
- Off-mode macros include `PIN_OFF_NONE`, `PIN_OFF_OUTPUT_HIGH`, `PIN_OFF_OUTPUT_LOW`, `PIN_OFF_INPUT_PULLUP`, `PIN_OFF_INPUT_PULLDOWN`, and `PIN_OFF_WAKEUPENABLE`.
- Address helper macros include `OMAP_IOPAD_OFFSET()`, `OMAP2420_CORE_IOPAD()`, `OMAP2430_CORE_IOPAD()`, `OMAP3_CORE1_IOPAD()`, `OMAP3430_CORE2_IOPAD()`, `OMAP3630_CORE2_IOPAD()`, `OMAP3_WKUP_IOPAD()`, `DM814X_IOPAD()`, `DM816X_IOPAD()`, `AM33XX_IOPAD()`, `AM33XX_PADCONF()`, `OMAP_PADCONF_OFFSET()`, `OMAP4_IOPAD()`, and `OMAP5_IOPAD()`.
- Common UART RX pad offsets are provided for OMAP3 and OMAP4 board use.

## Control Flow

There is no executable control flow. Device-tree source preprocessing expands constants and address helpers into the multi-cell values expected by OMAP pinctrl nodes. The helper macros are intentionally shaped to emit adjacent device-tree cells, for example an offset cell followed by configuration and mux cells.

## Dependencies

- This header has no external include dependency.
- It depends on OMAP padconf register layouts and on the OMAP pinctrl driver interpreting offset/configuration cells consistently.
- The physical address helper macros depend on SoC-specific base offsets encoded in the file.

## Integration Points

- Integrated by OMAP family `.dts` and `.dtsi` pinctrl nodes.
- Provides the symbolic layer between board schematics, SoC TRM padconf offsets, and Linux pinctrl configuration values.
- The macros support both physical-address-oriented and padconf-offset-oriented DTS styles.

## Risks

- Address helper mistakes can produce syntactically valid but wrong pad offsets.
- Composite macros mix mux and pad configuration bits; missing `INPUT_EN` or wrong pull bits can break peripheral operation even if the mux mode is correct.
- The multi-cell macro style is unusual C-preprocessor syntax for device trees; careless reuse outside DTS contexts may not compile as expected.
- Values are ABI-like for device trees and should not be renumbered.

## Test/Build Signals

- OMAP DTS builds catch syntax errors, undefined macros, and include-guard problems.
- `dtbs_check` can catch binding-shape mistakes where schemas exist, but it may not validate exact pad offsets.
- Hardware validation should confirm pin muxing, pull behavior, off-mode behavior, and wakeup events across suspend/resume.
