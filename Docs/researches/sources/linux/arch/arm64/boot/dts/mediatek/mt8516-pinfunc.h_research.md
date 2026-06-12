# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt8516-pinfunc.h

## Purpose
This header defines the pinmux constants for MediaTek MT8516 boards. It lets DTS files express pin selection in named form across GPIO, audio, UART, external bus, NAND, antenna-select, and debug-monitor functions.

## Important APIs/data structures
The core structure is the macro namespace `MT8516_PIN_<n>_<name>__FUNC_<function>`. Each macro expands to `MTK_PIN_NO(<n>) | <mode>`, reusing `MTK_PIN_NO()` from `<dt-bindings/pinctrl/mt65xx.h>`. The naming scheme also preserves the default pad label such as `EINT`, `PWRAP`, or bus-specific roles.

## Control flow
There is no executable logic. DTS compilation is the only "flow": board descriptions include the header, embed the macros in pinctrl properties, and produce encoded values for the kernel pinctrl driver.

## Dependencies
The file depends on the shared MediaTek pinctrl binding header and on MT8516 DTS users matching these symbolic mux values with the actual SoC pin controller implementation.

## Integration points
Integration is through MT8516 `.dts/.dtsi` files, pinctrl groups, GPIO mode selection, and any bindings that consume MediaTek pin function integers.

## Risks
This file mixes many unrelated alternate roles on the same pads, so misuse is easy when a board description is ported between variants. The repetitive macro grid also makes bad mode numbers, stale signal names, and incomplete coverage realistic maintenance risks.

## Test/build signals
Build validation is mainly successful device-tree compilation. Runtime validation comes from peripherals tied to these muxes: UART consoles, I2S/TDM audio, PWRAP, or NAND fail obviously if the wrong macro is chosen.
