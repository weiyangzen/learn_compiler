# Research: sources/linux/arch/arm/boot/dts/microchip/sama7d65-pinfunc.h

## Purpose
Supplies the SAMA7D65 pin multiplexing binding constants used by DTS files to choose peripheral functions per pin.

## Important APIs/Data Structures
Like the older SAMA headers, it defines `PINMUX_PIN(no, func, ioset)` and then a large macro namespace of `PIN_PAx/__GPIO/__FLEXCOM/...` constants for each pin and alternate function. The addition of multiple `ioset` values reflects the SoC’s richer mux topology.

## Control Flow
The header has declarative data only. DTS files reference the packed constants, and the runtime pinctrl driver decodes them during pin configuration.

## Dependencies
Depends on the SAMA7D65 pinctrl binding contract and on DTS sources including the header correctly. The packed-value scheme must match what the platform pinctrl driver expects.

## Integration Points
Board descriptions in the Microchip DTS subtree use this header to express pin ownership for interfaces such as SDMMC, FLEXCOM, Ethernet, LCDC, timers, and audio blocks without embedding raw numbers.

## Risks
Because the file is dense and value-heavy, human review is difficult. Wrong `ioset` or function encodings can survive compilation and only appear as runtime I/O misconfiguration.

## Test/Build Signals
Successful DT compilation and correct runtime behavior of board peripherals are the key signals. Header/driver drift usually manifests as either missing macro names during build or nonworking pins on hardware.
