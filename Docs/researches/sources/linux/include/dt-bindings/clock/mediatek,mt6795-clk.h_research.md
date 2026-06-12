# Research: sources/linux/include/dt-bindings/clock/mediatek,mt6795-clk.h

## Purpose
This header defines device-tree clock binding IDs for MediaTek MT6795. It is an ABI-facing constants file: DTS/DTSI files and clock-controller drivers use these numeric IDs to refer to the same hardware clocks without embedding magic numbers in device trees.

## Important APIs/Data Structures
The exported API is the set of `#define` constants in the header. This file contains 249 binding macros after excluding include guards, with naming families led by `CLK_MM_DISP` (20), `CLK_MM_MDP` (11), `CLK_TOP_TVDPLL` (7), `CLK_TOP_APLL1` (7), `CLK_TOP_APLL2` (7), `CLK_TOP_UNIVPLL` (6), `CLK_TOP_UNIV` (5), `CLK_TOP_DMPLL` (5). Parsed numeric IDs span 0 to 127 with 128 unique values; the largest contiguous run is 0-127, and the full span has no holes. Values are reused by 121 macros, which usually means the file describes multiple provider-local ID spaces rather than one global namespace.

Important endpoint or sizing macros: `CLK_TOP_NR_CLK`=127, `CLK_APMIXED_NR_CLK`=12, `CLK_INFRA_NR_CLK`=16, `CLK_PERI_NR_CLK`=34, `CLK_MFG_NR_CLK`=4, `CLK_MM_NR_CLK`=42, `CLK_VDEC_NR_CLK`=2, `CLK_VENC_NR_CLK`=4

Representative IDs: `CLK_TOP_ADSYS_26M`=0, `CLK_TOP_CLKPH_MCK_O`=1, `CLK_TOP_USB_SYSPLL_125M`=2, `CLK_TOP_DSI0_DIG`=3, `CLK_VENC_VENC`=1, `CLK_VENC_JPGENC`=2, `CLK_VENC_JPGDEC`=3, `CLK_VENC_NR_CLK`=4.

Visible section comments include: `TOPCKGEN`, `APMIXED_SYS`, `INFRA_SYS`, `PERI_SYS`, `MFG`, `MM_SYS`, `VDEC_SYS`, `VENC_SYS`. The domain tokens visible in the macro names include `PLL`, `DIV`, `BUS`, `PER`, `AXI`, `UART`, `I2C`, `SPI`, `USB`, `DISP`, `AUDIO`, `PWM`, `RTC`, `VDEC`, `VENC`, `MFG`, `INFRA`, `TOP`, which indicates the clock-controller blocks or peripheral groups covered by this binding. Where IDs restart at zero, the intended namespace is the individual clock provider block named by the surrounding compatible/device-tree node, not the whole header file.

## Control Flow
There is no runtime control flow in this header. The only control structure is preprocessor inclusion: `_DT_BINDINGS_CLK_MT6795_H`. During a kernel or device-tree build, the C preprocessor resolves these names to integers before the DTS compiler or C compiler sees the final clock specifiers.

## Dependencies
No other headers are included; consumers get only preprocessor constants. The real dependency is contractual rather than procedural: every numeric ID here must match the corresponding provider-side clock table in the platform clock controller and every device-tree `clocks = <&... ID>` reference that includes this binding.

## Integration Points
This file integrates with device-tree sources that include the binding and with platform clock providers that expose the same ID space through `#clock-cells`. Peripheral nodes consume the constants in `clocks` properties, while the clock driver maps the numeric cell value to the concrete gate, mux, divider, PLL, fixed-factor clock, or subsystem clock registered with the common clock framework.

## Risks
The main risk is ABI drift: renumbering, deleting, or reusing an existing value can silently bind a DTS consumer to the wrong hardware clock. Headers with repeated local IDs require extra care because the same integer may be valid for different provider nodes. Non-contiguous ranges and explicit reserved holes should be preserved because drivers may size arrays by count/end macros while DTS files may keep older IDs. Adding new IDs is safest at the end of the relevant range or in a clearly reserved section, with matching provider-table updates.

## Test/Build Signals
Useful signals are successful preprocessing and DT schema/device-tree builds for boards that include this header, plus kernel builds that compile the matching clock provider. A focused review should compare the highest IDs and any `*_END`, `*_NR_CLKS`, or `*_CLK_NUM` sentinel against the provider's registered clock count, then build representative DTS files that reference the constants.
