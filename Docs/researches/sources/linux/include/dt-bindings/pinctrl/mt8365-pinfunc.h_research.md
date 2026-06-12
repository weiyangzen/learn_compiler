# Research: sources/linux/include/dt-bindings/pinctrl/mt8365-pinfunc.h

## Purpose

This header is the MediaTek MT8365 device-tree pin function catalog. It lets MT8365 board `.dts` files refer to pin mux selections by readable macro names instead of hand-coded numeric pin/function values. The file enumerates pins 0 through 144 and, for each pad, exposes the GPIO function plus the alternate functions supported by that pad, such as DPI display signals, PWM, I2S/TDM audio, UART, SPI, connectivity control, memory-card, camera, and debug monitor signals.

## Important APIs/Data Structures

- `MT8365_PIN_<n>_<pad>__FUNC_<function>` constants are the public binding API.
- Each value is encoded as `MTK_PIN_NO(<pin-number>) | <mux-mode>`, so the low bits carry the mux mode and the `MTK_PIN_NO()` helper carries the pin index in the format expected by MediaTek pinctrl bindings.
- Mux mode `0` consistently represents GPIO for the same pin where a GPIO function exists.
- Higher mux values, usually `1` through `7`, select peripheral functions or debug monitor outputs.
- The header includes `<dt-bindings/pinctrl/mt65xx.h>`, which supplies `MTK_PIN_NO()`.

## Control Flow

There is no runtime control flow. The C preprocessor expands macros when compiling device-tree sources. A board DTS selects one of these constants in a pinctrl property, and the kernel's MediaTek pinctrl driver interprets the packed integer after the DTB is loaded.

## Dependencies

- Depends directly on `dt-bindings/pinctrl/mt65xx.h`.
- Depends semantically on the MT8365 pinctrl driver and SoC pin tables agreeing with the pin numbers and mux mode values declared here.
- Used by device-tree source files that include this binding header.

## Integration Points

- Integrates with MT8365 board and SoC device trees through `pinctrl-*` properties.
- Integrates with Linux pinctrl core through the MediaTek pinctrl driver, which decodes the packed pin/function selector.
- Peripheral nodes such as display, audio, SPI, UART, storage, and connectivity controllers rely on these constants to claim the correct pad function groups.

## Risks

- Incorrect numeric mux values can silently route a pad to the wrong peripheral and cause board bring-up failures.
- The macro names are part of the device-tree ABI; renaming or removing constants can break existing device trees.
- Since the file is a large generated-style catalog, duplicated pin numbers, missing GPIO modes, or copied wrong function names are easy to miss in review.
- The binding assumes `MTK_PIN_NO()` packing remains compatible with the MediaTek driver.

## Test/Build Signals

- `dtc` preprocessing should succeed for MT8365 device trees that include this header.
- Kernel builds exercising MT8365 DTS files will catch missing macro names or include-path problems.
- Runtime validation comes from pinctrl debugfs/state inspection and peripheral bring-up on MT8365 hardware.
- There are no executable unit tests in this header; correctness is mostly checked by DTS compilation and hardware behavior.
