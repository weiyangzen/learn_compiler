# Research: sources/linux/include/dt-bindings/clock/vf610-clock.h

## Purpose
Defines clock identifiers for Freescale/NXP Vybrid VF610. It exposes the SoC clock tree to device tree, including oscillators, PLLs/PFDs, muxes, dividers, gates, bypasses, and peripheral clocks.

## Important APIs/Data Structures
The public namespace is `VF610_CLK_*`, starting with dummy and oscillator roots such as `VF610_CLK_SIRC_128K`, PLL/PFD clocks such as `VF610_CLK_PLL*_PFD*`, bus and peripheral gates for UART, ENET, DSPI, I2C, SAI, USB, SDHC, NFC, ADC/DAC, display, and ending with Ethernet switch MAC table clocks.

## Control Flow
No functions execute. DTS clock specifiers reference these IDs, and the VF610 clock driver maps them to its registered clock objects.

## Dependencies
No includes. It depends on the VF610 clock driver and DT binding preserving the ordinal clock table.

## Integration Points
Used by VF610 SoC and board DTS files to connect device nodes to CCM clock resources through common clock framework specifiers.

## Risks
The long ordinal table is ABI-like and should not be reordered. Similar PLL, PFD, bypass, and gate names invite wrong-ID use. Any provider array sized from the last ID must cover all values used by DT.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are successful `clk_get()` for VF610 peripherals, correct rates, and probe failures when IDs are absent from the provider.
