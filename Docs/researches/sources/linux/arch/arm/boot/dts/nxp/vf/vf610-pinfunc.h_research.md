# Research: sources/linux/arch/arm/boot/dts/nxp/vf/vf610-pinfunc.h

## Purpose
This header defines the VF610 pin multiplexing table used by device tree files. It converts each pad/function option into a macro that expands to the tuple the Vybrid pinctrl binding expects.

## Important APIs/Data Structures
`ALT0` through `ALT7` encode mux modes, and each `VF610_PAD_*__*` macro expands to `<mux_reg input_reg mux_mode input_val>`. The file is effectively a generated lookup table for all Vybrid pad routes.

## Control Flow
There is no runtime control path in the header. The macros are compiled into DTBs via DTS includes, then parsed by the VF610 pinctrl driver during early device instantiation.

## Dependencies
It depends on the Vybrid device-tree binding format and the underlying IOMUX register map. DTS files that include it also depend on those tuple widths and field order staying stable.

## Integration Points
VF610 board DTS files use these macros inside pinctrl groups for UART, ENET, LCD, QSPI, audio, and GPIO routing. The header therefore sits directly on the integration boundary between board description and SoC pin controller driver.

## Risks
Tuple-style macros are powerful but opaque; a wrong input register or input select value can be hard to spot in review. The header is also large enough that duplication and stale alternates are realistic maintenance hazards.

## Test/Build Signals
DT compilation catches missing macro names and syntax issues. Functional validation requires booting VF610 hardware and exercising the interfaces whose mux values are described here.
