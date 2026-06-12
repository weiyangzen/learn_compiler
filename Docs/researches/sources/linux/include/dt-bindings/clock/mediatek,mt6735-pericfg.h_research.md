# Research: sources/linux/include/dt-bindings/clock/mediatek,mt6735-pericfg.h

## Purpose
This header defines device-tree clock binding IDs for MediaTek MT6735. It is an ABI-facing constants file: DTS/DTSI files and clock-controller drivers use these numeric IDs to refer to the same hardware clocks without embedding magic numbers in device trees.

## Important APIs/Data Structures
The exported API is the set of `#define` constants in the header. This file contains 30 binding macros after excluding include guards, with naming families led by `CLK_PERI_MSDC30` (4), `CLK_PERI_DISP` (1), `CLK_PERI_THERM` (1), `CLK_PERI_PWM1` (1), `CLK_PERI_PWM2` (1), `CLK_PERI_PWM3` (1), `CLK_PERI_PWM4` (1), `CLK_PERI_PWM5` (1). Parsed numeric IDs span 0 to 29 with 30 unique values; the largest contiguous run is 0-29, and the full span has no holes. No duplicate simple numeric values were detected.

Important endpoint or sizing macros: No explicit count/end sentinel is defined in this file.

Representative IDs: `CLK_PERI_DISP_PWM`=0, `CLK_PERI_THERM`=1, `CLK_PERI_PWM1`=2, `CLK_PERI_PWM2`=3, `CLK_PERI_I2C3`=26, `CLK_PERI_AUXADC`=27, `CLK_PERI_SPI0`=28, `CLK_PERI_IRTX`=29.

The header is organized as a flat list of clock IDs without explicit short section comments. The domain tokens visible in the macro names include `PER`, `UART`, `I2C`, `SPI`, `USB`, `DISP`, `PWM`, `PERI`, `ADC`, `DMA`, which indicates the clock-controller blocks or peripheral groups covered by this binding. The simple numeric values form a single apparent ID namespace for this binding header.

## Control Flow
There is no runtime control flow in this header. The only control structure is preprocessor inclusion: `_DT_BINDINGS_CLK_MT6735_PERICFG_H`. During a kernel or device-tree build, the C preprocessor resolves these names to integers before the DTS compiler or C compiler sees the final clock specifiers.

## Dependencies
No other headers are included; consumers get only preprocessor constants. The real dependency is contractual rather than procedural: every numeric ID here must match the corresponding provider-side clock table in the platform clock controller and every device-tree `clocks = <&... ID>` reference that includes this binding.

## Integration Points
This file integrates with device-tree sources that include the binding and with platform clock providers that expose the same ID space through `#clock-cells`. Peripheral nodes consume the constants in `clocks` properties, while the clock driver maps the numeric cell value to the concrete gate, mux, divider, PLL, fixed-factor clock, or subsystem clock registered with the common clock framework.

## Risks
The main risk is ABI drift: renumbering, deleting, or reusing an existing value can silently bind a DTS consumer to the wrong hardware clock. Headers with repeated local IDs require extra care because the same integer may be valid for different provider nodes. Non-contiguous ranges and explicit reserved holes should be preserved because drivers may size arrays by count/end macros while DTS files may keep older IDs. Adding new IDs is safest at the end of the relevant range or in a clearly reserved section, with matching provider-table updates.

## Test/Build Signals
Useful signals are successful preprocessing and DT schema/device-tree builds for boards that include this header, plus kernel builds that compile the matching clock provider. A focused review should compare the highest IDs and any `*_END`, `*_NR_CLKS`, or `*_CLK_NUM` sentinel against the provider's registered clock count, then build representative DTS files that reference the constants.
