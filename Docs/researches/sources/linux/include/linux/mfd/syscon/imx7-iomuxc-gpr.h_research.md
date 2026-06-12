# Research: sources/linux/include/linux/mfd/syscon/imx7-iomuxc-gpr.h

## Purpose
This header defines i.MX7 IOMUXC GPR offsets and key bit fields for ENET clocking, CSI muxing, IRQ masking, and PCIe PHY status.

## Important APIs and Data Structures
The dominant symbol family is `IMX7D_GPR1` across 48 lines. Representative macros/constants: `IOMUXC_GPR0`, `IOMUXC_GPR1`, `IOMUXC_GPR2`, `IOMUXC_GPR3`, `IOMUXC_GPR4`, `IOMUXC_GPR5`, `IOMUXC_GPR6`, `IOMUXC_GPR7`, `IOMUXC_GPR8`, `IOMUXC_GPR9`, `IOMUXC_GPR10`, `IOMUXC_GPR11`, `IOMUXC_GPR12`, `IOMUXC_GPR13`, `IOMUXC_GPR14`, `IOMUXC_GPR15`, and 17 more. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. The constants are meant for syscon/regmap users that already obtained a system-controller regmap.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; device-tree compatible/phandle lookups resolve to the intended regmap.
