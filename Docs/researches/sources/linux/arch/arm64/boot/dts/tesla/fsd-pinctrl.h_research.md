# Research: sources/linux/arch/arm64/boot/dts/tesla/fsd-pinctrl.h

## Purpose
This header provides Tesla FSD device-tree constants for pad pull settings, drive strength levels, and pin function selection.

## Important APIs/data structures
The constants fall into three groups: pull control (`FSD_PIN_PULL_*`), drive strength (`FSD_PIN_DRV_LV*`), and mux function values (`FSD_PIN_FUNC_*`, including `FSD_PIN_FUNC_EINT`). Together they form the public numeric vocabulary used by FSD pinctrl properties in DTS.

## Control flow
No runtime flow exists. DTS preprocessing substitutes these symbolic values into pin configuration cells.

## Dependencies
It depends on the Tesla/Samsung-derived FSD pinctrl binding and driver understanding the same encodings for pulls, drive levels, and mux modes.

## Integration points
The header integrates with FSD board and SoC DTS files, pin controller nodes, and interrupt-capable pin configurations via the external interrupt function value.

## Risks
The concise macro set hides a lot of hardware meaning, so accidental reuse of the wrong drive or function macro can produce subtle electrical or routing bugs. `FSD_PIN_FUNC_F` being an alias for the interrupt mode is also easy to miss without reading the header.

## Test/build signals
Build signals are limited to successful macro expansion. Runtime signals include missing GPIO interrupts, wrong directionality, or signal integrity issues caused by bad pull/drive selections.
