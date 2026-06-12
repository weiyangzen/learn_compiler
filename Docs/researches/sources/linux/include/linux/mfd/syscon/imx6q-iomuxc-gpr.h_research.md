# Research: sources/linux/include/linux/mfd/syscon/imx6q-iomuxc-gpr.h

## Purpose
This header defines i.MX6Q IOMUXC general-purpose register offsets and bit fields for clock routing, display, ENET, PCIe, USB, camera, and AXI behavior.

## Important APIs and Data Structures
The dominant symbol family is `IMX6Q_GPR13` across 472 lines. Representative macros/constants: `IOMUXC_GPR0`, `IOMUXC_GPR1`, `IOMUXC_GPR2`, `IOMUXC_GPR3`, `IOMUXC_GPR4`, `IOMUXC_GPR5`, `IOMUXC_GPR6`, `IOMUXC_GPR7`, `IOMUXC_GPR8`, `IOMUXC_GPR9`, `IOMUXC_GPR10`, `IOMUXC_GPR11`, `IOMUXC_GPR12`, `IOMUXC_GPR13`, `IMX6Q_GPR0_CLOCK_8_MUX_SEL_MASK`, `IMX6Q_GPR0_CLOCK_8_MUX_SEL_AUDMUX_RXCLK_P7_MUXED`, and 416 more. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/bitops.h`. The constants are meant for syscon/regmap users that already obtained a system-controller regmap.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; device-tree compatible/phandle lookups resolve to the intended regmap.
