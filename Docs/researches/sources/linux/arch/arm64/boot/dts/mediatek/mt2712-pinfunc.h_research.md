# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt2712-pinfunc.h

## Purpose
This header defines MediaTek MT2712 pin function selection constants for use in device-tree pinctrl configurations. It maps each pin number to one or more alternate functions encoded through the MediaTek `MTK_PIN_NO()` convention.

## Important APIs/data structures
The file includes `<dt-bindings/pinctrl/mt65xx.h>` and exports 902 `#define` macros across 1123 lines. The macro naming pattern is:

- `MT2712_PIN_<pin_number>_<pin_name>__FUNC_<function>`

Each macro expands to:

- `(MTK_PIN_NO(<n>) | <function_selector>)`

Important structural properties:

- Coverage runs from pin `0` through pin `209`, ending with PCIe-related `PERSTB`, `CLKREQN`, and `WAKEEN` pins.
- Function selector `0` consistently represents GPIO mode.
- Alternate selectors map pins to interrupts, display, PCM/DAI, NAND/MSDC, USB, debug monitor, camera, keypad, PCIe, and many other SoC functions.
- The external dependency on `MTK_PIN_NO()` means the encoded value is not a raw tuple like the NXP headers; it is a compact pin-number-plus-mode representation defined by the shared MediaTek binding header.

## Control flow
There is no executable control flow. Declarative use looks like:

1. DTS pinctrl nodes include this header.
2. A pin configuration references `MT2712_PIN_*__FUNC_*` macros.
3. The preprocessor expands each symbol into the encoded pin/mode integer.
4. MediaTek pinctrl code interprets that integer according to the `mt65xx` binding conventions.

Within the file, entries are grouped by pin number, effectively making each pin a small table of legal alternate modes.

## Dependencies
- Direct dependency on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO()`.
- Indirect dependency on MediaTek pinctrl DTS binding semantics and the runtime pinctrl driver.
- DTS consumers must use function selectors consistent with actual board wiring and electrical capabilities.

## Integration points
- MT2712 board DTS and SoC DTSI pinctrl groups.
- Shared MediaTek pinctrl binding infrastructure through `mt65xx.h`.
- Peripheral enablement across display, storage, audio, USB, keypad, camera, PCIe, and debug subsystems.

Compared with the Freescale pinfunc headers in this work item, this file integrates through a shared macro encoding scheme rather than five-cell register tuples.

## Risks
- Encoded integers are compact and easy to use incorrectly if a DTS author picks the wrong alternate mode for a pin.
- Because the binding depends on `MTK_PIN_NO()`, any change in the shared macro semantics would affect every exported constant here.
- The file is large enough that manual edits risk missing a selector value or introducing an inconsistent function name.
- Compile-time validity does not guarantee the selected function is available or appropriate for a specific board design.

## Test/build signals
- The include of `mt65xx.h` gives a clear compile-time dependency; missing or changed shared bindings would fail preprocessing.
- DT compilation validates syntax and symbol resolution, but not electrical or mux correctness.
- Runtime peripheral bring-up on MT2712 hardware is the meaningful validation signal, especially for heavily multiplexed pins.
