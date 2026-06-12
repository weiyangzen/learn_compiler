# Research: sources/linux/arch/arm64/boot/dts/ti/k3-pinctrl.h

## Purpose
This header defines the device-tree pinctrl bitfield vocabulary for TI K3 SoCs. It standardizes how DTS files describe pull settings, input enablement, Schmitt trigger behavior, wake-up policy, debounce, drive strength, and deep-sleep state.

## Important APIs/data structures
The core structure is a set of bit-shift macros such as `PULLUDEN_SHIFT`, `RXACTIVE_SHIFT`, and `WKUP_EN_SHIFT`, followed by composed value macros like `PIN_INPUT`, `PIN_OUTPUT_PULLUP`, `PIN_WKUP_EN_LEVEL_LOW`, and deep-sleep variants such as `PIN_DS_OUTPUT_LOW`. The `*_IOPAD(pa, val, muxmode)` macros package an address offset plus the chosen configuration and mux mode for many K3 SoC families.

## Control flow
There is no runtime control flow. DTS authors combine these macros into pinctrl cells, and the pinctrl driver later interprets the encoded bitfields.

## Dependencies
The file depends on TI K3 pinctrl bindings and drivers using the same field layout. It also assumes each SoC family listed in the `*_IOPAD` helpers shares the same low-level encoding model.

## Integration points
Integration is broad: all K3 board and SoC DTS files that define pin muxing, GPIO ranges, wake-up pins, or deep-sleep pad states depend on this header.

## Risks
This header encodes many orthogonal settings into shared integers, so misuse is easy and often silent. The helper macros make common cases safer, but direct bitfield composition can still produce contradictory states.

## Test/build signals
Build-time signals are undefined-macro or syntax failures if DTS usage is wrong. Runtime signals show up as incorrect pad direction, wake behavior, debounce behavior, or sleep-state retention.
