# Research: sources/linux/include/dt-bindings/clock/rk3328-cru.h

## Purpose
This header defines the Rockchip RK3328 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `356` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3328_H`).
- Declared includes: None declared in this header.
- Main definition groups: `core clocks`, `sclk gates (special clocks)`, `dclk gates`, `aclk gates`, `pclk gates`, `hclk gates`, `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 174, `SCLK` 73, `PCLK` 37, `HCLK` 33, `ACLK` 28, `PLL` 5, `DCLK` 3, `ARMCLK` 1.
- Numeric shape: Parsed integer IDs span `0` through `341` across 356 numeric constants; visible gaps: 16-17, 20, 170-174, 185-199, 237-307, 327.

Section details:
- `core clocks`: 6 definitions, numeric span `1`-`6`; examples: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `PLL_NPLL`, `ARMCLK`.
- `sclk gates (special clocks)`: 73 definitions, numeric span `30`-`102`; examples: `SCLK_RTC32K`, `SCLK_SDMMC_EXT`, `SCLK_SPI`, `SCLK_SDMMC`, ... , `SCLK_MAC2IO_SRC`, `SCLK_MAC2IO`, `SCLK_MAC2PHY`, `SCLK_MAC2IO_EXT`.
- `dclk gates`: 5 definitions, numeric span `120`-`124`; examples: `DCLK_LCDC`, `DCLK_HDMIPHY`, `HDMIPHY`, `USB480M`, `DCLK_LCDC_SRC`.
- `aclk gates`: 28 definitions, numeric span `130`-`157`; examples: `ACLK_AXISRAM`, `ACLK_VOP_PRE`, `ACLK_USB3OTG`, `ACLK_RGA_PRE`, ... , `ACLK_RGA`, `ACLK_IEP`, `ACLK_CIF`, `ACLK_HDCP`.
- `pclk gates`: 37 definitions, numeric span `200`-`236`; examples: `PCLK_GPIO0`, `PCLK_GPIO1`, `PCLK_GPIO2`, `PCLK_GPIO3`, ... , `PCLK_DCF`, `PCLK_SARADC`, `PCLK_ACODECPHY`, `PCLK_WDT`.
- `hclk gates`: 33 definitions, numeric span `308`-`341`; examples: `HCLK_PERI`, `HCLK_TSP`, `HCLK_GMAC`, `HCLK_I2S0_8CH`, ... , `HCLK_PDM`, `HCLK_IEP`, `HCLK_RGA`, `HCLK_HDCP`.
- `soft-reset indices`: 174 definitions, numeric span `0`-`184`; examples: `SRST_CORE0_PO`, `SRST_CORE1_PO`, `SRST_CORE2_PO`, `SRST_CORE3_PO`, ... , `SRST_RKVENC_H265_DSP`, `SRST_RKVENC_H264_A`, `SRST_RKVENC_H264_H`, `SRST_RKVENC_INTMEM`.

Representative exported names: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `PLL_NPLL`, `ARMCLK`, `SCLK_RTC32K`, ... , `SRST_RKVENC_H265_A`, `SRST_RKVENC_H265_P`, `SRST_RKVENC_H265_CORE`, `SRST_RKVENC_H265_DSP`, `SRST_RKVENC_H264_A`, `SRST_RKVENC_H264_H`, `SRST_RKVENC_INTMEM`.

## Control Flow
There is no runtime control flow in this header. During preprocessing, consumers include the file, the include guard prevents duplicate expansion, and the numeric macros become literal IDs in device-tree sources or in C tables. Runtime behavior is driven by the matching clock/reset provider driver that interprets these IDs after a DTS/DTB consumer passes them through common clock, reset, or power-domain framework calls.

## Dependencies
- C preprocessor support for include guards and integer macro expansion.
- Linux device-tree binding conventions for clock, reset, and power-domain specifier cells.
- Matching provider-side driver tables that use the same numeric IDs as this header.

## Integration Points
- Device-tree source files include this header to write symbolic clock/reset IDs instead of raw integers.
- Clock-controller drivers use the same constants, or arrays indexed by these constants, to register provider outputs with the Linux common clock framework.
- Reset-controller and power-domain consumers use the reset/domain groups when this header defines them; absent groups mean the file only contributes clock IDs.
- The binding is part of the kernel UAPI-like DTS ABI: compiled DTBs may outlive a kernel build, so stable numbering is the integration contract.

## Risks
- The numeric values are ABI: renumbering, reusing a removed slot, or changing section ordering can break existing DTS/DTB users even when the C preprocessor still compiles.
- Rockchip CRU headers use separated numeric bands for PLLs, SCLK/ACLK/PCLK/HCLK gates, and resets; filling apparent gaps without checking provider tables can collide with reserved hardware indices.

## Test/Build Signals
- A useful build signal is successful preprocessing of DTS files and C drivers that include this header; because it is macro-only, there is no runtime control path inside the header itself.
- Binding-schema validation can catch misspelled constants indirectly when DTS examples or board files include the header and use these IDs in clock/reset specifiers.
- For Rockchip CRU headers, boot tests that exercise UART, MMC, display/video, and reset consumers give practical coverage for the major ID bands.
