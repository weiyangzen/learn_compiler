# Research: sources/linux/include/dt-bindings/clock/rk3036-cru.h

## Purpose
This header defines the Rockchip RK3036 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `156` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3036_H`).
- Declared includes: None declared in this header.
- Main definition groups: `core clocks`, `sclk gates (special clocks)`, `aclk gates`, `pclk gates`, `hclk gates`, `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 78, `SCLK` 34, `PCLK` 19, `HCLK` 15, `ACLK` 6, `PLL` 3, `ARMCLK` 1.
- Numeric shape: Parsed integer IDs span `0` through `478` across 156 numeric constants; visible gaps: 6-7, 10-11, 18, 35-38, 42, 46, 49-50, 53-54 ....

Section details:
- `core clocks`: 4 definitions, numeric span `1`-`4`; examples: `PLL_APLL`, `PLL_DPLL`, `PLL_GPLL`, `ARMCLK`.
- `sclk gates (special clocks)`: 34 definitions, numeric span `64`-`161`; examples: `SCLK_GPU`, `SCLK_SPI`, `SCLK_SDMMC`, `SCLK_SDIO`, ... , `SCLK_MACREF`, `SCLK_MACPLL`, `SCLK_SFC`, `SCLK_USB480M`.
- `aclk gates`: 6 definitions, numeric span `194`-`210`; examples: `ACLK_DMAC2`, `ACLK_LCDC`, `ACLK_VIO`, `ACLK_VCODEC`, `ACLK_CPU`, `ACLK_PERI`.
- `pclk gates`: 19 definitions, numeric span `320`-`369`; examples: `PCLK_GPIO0`, `PCLK_GPIO1`, `PCLK_GPIO2`, `PCLK_GRF`, ... , `PCLK_PERI`, `PCLK_DDRUPCTL`, `PCLK_WDT`, `PCLK_ACODEC`.
- `hclk gates`: 15 definitions, numeric span `449`-`478`; examples: `HCLK_OTG0`, `HCLK_OTG1`, `HCLK_NANDC`, `HCLK_SFC`, ... , `HCLK_VIO_BUS`, `HCLK_VCODEC`, `HCLK_CPU`, `HCLK_PERI`.
- `soft-reset indices`: 78 definitions, numeric span `0`-`131`; examples: `SRST_CORE0`, `SRST_CORE1`, `SRST_CORE0_DBG`, `SRST_CORE1_DBG`, ... , `SRST_LCDC1_D`, `SRST_GPU`, `SRST_GPU_NIU_A`, `SRST_DBG_P`.

Representative exported names: `PLL_APLL`, `PLL_DPLL`, `PLL_GPLL`, `ARMCLK`, `SCLK_GPU`, `SCLK_SPI`, `SCLK_SDMMC`, ... , `SRST_VCODEC_NIU_A`, `SRST_LCDC1_A`, `SRST_LCDC1_H`, `SRST_LCDC1_D`, `SRST_GPU`, `SRST_GPU_NIU_A`, `SRST_DBG_P`.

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
