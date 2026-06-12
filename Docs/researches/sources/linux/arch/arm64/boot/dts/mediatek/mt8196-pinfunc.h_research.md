# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt8196-pinfunc.h

## Purpose
This header is the pin multiplexing vocabulary for the MediaTek MT8196 device trees. It gives DTS authors symbolic names for each GPIO pin and each alternate function so board files can describe pinctrl states without hard-coding numeric mux values.

## Important APIs/data structures
The file is one large macro table. Each entry encodes a pin/function pair as `MTK_PIN_NO(<pin>) | <muxmode>`, e.g. `PINMUX_GPIO0__FUNC_DMIC1_CLK`. The only external contract it relies on is `<dt-bindings/pinctrl/mt65xx.h>`, which supplies `MTK_PIN_NO()`.

## Control flow
There is no runtime control flow. The "flow" is compile-time expansion: DTS sources include this header, select macros in `pinmux = <...>` properties, and the device tree compiler resolves them into integers.

## Dependencies
It depends on the generic MediaTek pinctrl binding header and on DTS consumers using the same mux numbering that the MT8196 pinctrl driver expects.

## Integration points
The header integrates with MT8196 board `.dts` and `.dtsi` files, pinctrl state nodes, GPIO consumers, and the MediaTek arm64 boot DTS build.

## Risks
The file is large and mechanically repetitive, so copy/paste mistakes or off-by-one mux values are the main risk. A wrong symbolic mapping silently points DTS users at the wrong hardware function. Because many pins expose debug, audio, display, modem, and JTAG functions, accidental reuse of a conflicting macro can also misconfigure shared pads.

## Test/build signals
The primary signal is successful `dtc` compilation of MT8196 DTS files. Breakage usually appears as undefined macro errors or pinctrl behavior regressions at boot when a selected peripheral never probes or exposes the wrong signal routing.
