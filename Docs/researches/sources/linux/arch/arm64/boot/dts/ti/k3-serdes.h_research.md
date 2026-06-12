# Research: sources/linux/arch/arm64/boot/dts/ti/k3-serdes.h

## Purpose
This header publishes SERDES lane multiplexer constants for several TI K3 SoCs so DTS files can configure each lane's protocol routing symbolically.

## Important APIs/data structures
The file is organized by SoC generation and lane, with macros such as `J721E_SERDES0_LANE0_PCIE0_LANE0`, `AM64_SERDES0_LANE0_USB`, and `J784S4_SERDES4_LANE3_USB`. Each macro is the encoded mux selector for a particular lane/protocol option.

## Control flow
There is no executable logic. DTS files reference the constants in SERDES or mux configuration properties, and the numeric selectors are consumed by firmware or kernel drivers.

## Dependencies
It depends on TI SERDES bindings and drivers matching these exact selector values. The hardware-defined multiplexing differences between SoCs make this header strongly platform-specific.

## Integration points
Integration occurs in TI K3 SoC and board DTS files that enable PCIe, USB3, QSGMII, SGMII, or eDP on shared SERDES lane groups.

## Risks
The primary risk is selecting a legal but wrong lane function, especially on SoCs where multiple lanes have very similar option names. Because many selectors are small integers reused per lane, copy/paste between SoCs is particularly dangerous.

## Test/build signals
Build success only proves the constants exist. Runtime validation comes from link bring-up: PCIe, USB, Ethernet SERDES, or eDP failures often trace back to wrong lane mux settings.
