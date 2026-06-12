# Research: sources/linux/include/dt-bindings/clock/intel,agilex5-clkmgr.h

## Purpose
This header defines device-tree clock binding IDs for Intel Agilex 5. It is an ABI-facing constants file: DTS/DTSI files and clock-controller drivers use these numeric IDs to refer to the same hardware clocks without embedding magic numbers in device trees.

## Important APIs/Data Structures
The exported API is the set of `#define` constants in the header. This file contains 83 binding macros after excluding include guards, with naming families led by `AGILEX5_MAIN` (5), `AGILEX5_PERIPH` (5), `AGILEX5_S2F` (5), `AGILEX5_I2C` (5), `AGILEX5_EMAC` (4), `AGILEX5_L4` (4), `AGILEX5_USB31` (3), `AGILEX5_MPU` (3). Parsed numeric IDs span 0 to 82 with 83 unique values; the largest contiguous run is 0-82, and the full span has no holes. No duplicate simple numeric values were detected.

Important endpoint or sizing macros: No explicit count/end sentinel is defined in this file.

Representative IDs: `AGILEX5_OSC1`=0, `AGILEX5_CB_INTOSC_HS_DIV2_CLK`=1, `AGILEX5_CB_INTOSC_LS_CLK`=2, `AGILEX5_F2S_FREE_CLK`=3, `AGILEX5_SOFTPHY_REG_PCLK`=79, `AGILEX5_SOFTPHY_PHY_CLK`=80, `AGILEX5_SOFTPHY_CTRL_CLK`=81, `AGILEX5_NUM_CLKS`=82.

Visible section comments include: `fixed rate clocks`, `PLL clocks`, `fixed factor clocks`, `Gate clocks`. The domain tokens visible in the macro names include `PLL`, `DIV`, `BUS`, `PER`, `UART`, `I2C`, `SPI`, `USB`, `MMC`, `NAND`, `GPIO`, `CCU`, `SYS`, `PERI`, `TIMER`, `DMA`, which indicates the clock-controller blocks or peripheral groups covered by this binding. The simple numeric values form a single apparent ID namespace for this binding header.

## Control Flow
There is no runtime control flow in this header. The only control structure is preprocessor inclusion: `__DT_BINDINGS_INTEL_AGILEX5_CLKMGR_H`. During a kernel or device-tree build, the C preprocessor resolves these names to integers before the DTS compiler or C compiler sees the final clock specifiers.

## Dependencies
No other headers are included; consumers get only preprocessor constants. The real dependency is contractual rather than procedural: every numeric ID here must match the corresponding provider-side clock table in the platform clock controller and every device-tree `clocks = <&... ID>` reference that includes this binding.

## Integration Points
This file integrates with device-tree sources that include the binding and with platform clock providers that expose the same ID space through `#clock-cells`. Peripheral nodes consume the constants in `clocks` properties, while the clock driver maps the numeric cell value to the concrete gate, mux, divider, PLL, fixed-factor clock, or subsystem clock registered with the common clock framework.

## Risks
The main risk is ABI drift: renumbering, deleting, or reusing an existing value can silently bind a DTS consumer to the wrong hardware clock. Headers with repeated local IDs require extra care because the same integer may be valid for different provider nodes. Non-contiguous ranges and explicit reserved holes should be preserved because drivers may size arrays by count/end macros while DTS files may keep older IDs. Adding new IDs is safest at the end of the relevant range or in a clearly reserved section, with matching provider-table updates.

## Test/Build Signals
Useful signals are successful preprocessing and DT schema/device-tree builds for boards that include this header, plus kernel builds that compile the matching clock provider. A focused review should compare the highest IDs and any `*_END`, `*_NR_CLKS`, or `*_CLK_NUM` sentinel against the provider's registered clock count, then build representative DTS files that reference the constants.
