# Research: sources/linux/include/dt-bindings/clock/imx7ulp-clock.h

## Purpose
This header defines device-tree clock binding IDs for NXP/Freescale i.MX7ULP. It is an ABI-facing constants file: DTS/DTSI files and clock-controller drivers use these numeric IDs to refer to the same hardware clocks without embedding magic numbers in device trees.

## Important APIs/Data Structures
The exported API is the set of `#define` constants in the header. This file contains 93 binding macros after excluding include guards, with naming families led by `IMX7ULP_CLK` (93). Parsed numeric IDs span 0 to 48 with 49 unique values; the largest contiguous run is 0-48, and the full span has no holes. Values are reused by 44 macros, which usually means the file describes multiple provider-local ID spaces rather than one global namespace.

Important endpoint or sizing macros: `IMX7ULP_CLK_SCG1_END`=48, `IMX7ULP_CLK_PCC2_END`=25, `IMX7ULP_CLK_PCC3_END`=16, `IMX7ULP_CLK_SMC1_END`=1

Representative IDs: `IMX7ULP_CLK_DUMMY`=0, `IMX7ULP_CLK_ROSC`=1, `IMX7ULP_CLK_SOSC`=2, `IMX7ULP_CLK_FIRC`=3, `IMX7ULP_CLK_GPU2D`=15, `IMX7ULP_CLK_PCC3_END`=16, `IMX7ULP_CLK_ARM`=0, `IMX7ULP_CLK_SMC1_END`=1.

Visible section comments include: `SCG1`, `IMX7ULP_CLK_MIPI_PLL is unsupported and shouldn't be used in DT`, `PCC2`, `PCC3`, `SMC1`. The domain tokens visible in the macro names include `PLL`, `MUX`, `DIV`, `BUS`, `UART`, `I2C`, `SPI`, `USB`, `SDHC`, `USDHC`, `GPU`, `GPIO`, `DDR`, `SYS`, `MIPI`, `DMA`, which indicates the clock-controller blocks or peripheral groups covered by this binding. Where IDs restart at zero, the intended namespace is the individual clock provider block named by the surrounding compatible/device-tree node, not the whole header file.

## Control Flow
There is no runtime control flow in this header. The only control structure is preprocessor inclusion: `__DT_BINDINGS_CLOCK_IMX7ULP_H`. During a kernel or device-tree build, the C preprocessor resolves these names to integers before the DTS compiler or C compiler sees the final clock specifiers.

## Dependencies
No other headers are included; consumers get only preprocessor constants. The real dependency is contractual rather than procedural: every numeric ID here must match the corresponding provider-side clock table in the platform clock controller and every device-tree `clocks = <&... ID>` reference that includes this binding.

## Integration Points
This file integrates with device-tree sources that include the binding and with platform clock providers that expose the same ID space through `#clock-cells`. Peripheral nodes consume the constants in `clocks` properties, while the clock driver maps the numeric cell value to the concrete gate, mux, divider, PLL, fixed-factor clock, or subsystem clock registered with the common clock framework.

## Risks
The main risk is ABI drift: renumbering, deleting, or reusing an existing value can silently bind a DTS consumer to the wrong hardware clock. Headers with repeated local IDs require extra care because the same integer may be valid for different provider nodes. Non-contiguous ranges and explicit reserved holes should be preserved because drivers may size arrays by count/end macros while DTS files may keep older IDs. Adding new IDs is safest at the end of the relevant range or in a clearly reserved section, with matching provider-table updates.

## Test/Build Signals
Useful signals are successful preprocessing and DT schema/device-tree builds for boards that include this header, plus kernel builds that compile the matching clock provider. A focused review should compare the highest IDs and any `*_END`, `*_NR_CLKS`, or `*_CLK_NUM` sentinel against the provider's registered clock count, then build representative DTS files that reference the constants.
