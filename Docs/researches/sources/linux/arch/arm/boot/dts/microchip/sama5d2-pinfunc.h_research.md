# Research: sources/linux/arch/arm/boot/dts/microchip/sama5d2-pinfunc.h

## Purpose
Defines symbolic pin multiplexing constants for the SAMA5D2 SoC so DT sources can encode GPIO and peripheral mux selections in a compact binding-friendly form.

## Important APIs/Data Structures
The central macro is `PINMUX_PIN(no, func, ioset)`, which packs a pin number, mux function, and I/O set into one integer. The file then defines `PIN_PA*`, `PIN_PB*`, `PIN_PC*`, and `PIN_PD*` pin IDs plus hundreds of `PIN_<name>__<function>` constants built on that packing macro.

## Control Flow
There is no runtime flow. DTS files include the header and select the appropriate macro constants in pinctrl nodes; the kernel pinctrl driver later decodes the packed values during probe.

## Dependencies
Depends on Microchip/Atmel pinctrl binding conventions and on the matching SAMA5D2 pinctrl driver understanding the encoded `PINMUX_PIN` layout. It is consumed by DTS compilation rather than by C code.

## Integration Points
This header is an integration layer between human-readable DTS board descriptions and the numeric pinctrl binding expected by the SAMA5D2 runtime driver. It lets board files spell out alternatives like SDMMC, QSPI, FLEXCOM, timer, or NAND functions symbolically.

## Risks
Large binding headers can silently accumulate wrong alternate functions or pin numbers if not regenerated carefully. Because the values are packed integers, mismatches often compile cleanly but produce nonfunctional peripherals on hardware.

## Test/Build Signals
DTS compilation succeeding against symbolic pin names is the immediate build signal. Runtime peripheral bring-up on boards using these macros is the practical validation that the encoded mappings match silicon behavior.
