# Research: sources/linux/include/dt-bindings/clock/rk3188-cru-common.h

## Purpose
This header defines the Rockchip RK3188 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `229` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3188_COMMON_H`).
- Declared includes: None declared in this header.
- Main definition groups: `core clocks from`, `sclk gates (special clocks)`, `aclk gates`, `pclk gates`, `hclk gates`, `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 113, `PCLK` 36, `SCLK` 30, `HCLK` 26, `ACLK` 15, `PLL` 4, `CORE` 2, `DCLK` 2.
- Numeric shape: Parsed integer IDs span `1` through `473` across 229 numeric constants; visible gaps: 10-11, 16, 18, 23-25, 29, 31, 36-38, 94-97 ....

Section details:
- `core clocks from`: 7 definitions, numeric span `1`-`7`; examples: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `CORE_PERI`, `CORE_L2C`, `ARMCLK`.
- `sclk gates (special clocks)`: 32 definitions, numeric span `64`-`191`; examples: `SCLK_UART0`, `SCLK_UART1`, `SCLK_UART2`, `SCLK_UART3`, ... , `SCLK_SMC`, `SCLK_TSADC`, `DCLK_LCDC0`, `DCLK_LCDC1`.
- `aclk gates`: 15 definitions, numeric span `192`-`206`; examples: `ACLK_DMA1`, `ACLK_DMA2`, `ACLK_GPS`, `ACLK_LCDC0`, ... , `ACLK_CPU`, `ACLK_PERI`, `ACLK_VEPU`, `ACLK_VDPU`.
- `pclk gates`: 36 definitions, numeric span `320`-`355`; examples: `PCLK_GRF`, `PCLK_PMU`, `PCLK_TIMER0`, `PCLK_TIMER1`, ... , `PCLK_DDRUPCTL`, `PCLK_PUBL`, `PCLK_CIF0`, `PCLK_CIF1`.
- `hclk gates`: 26 definitions, numeric span `448`-`473`; examples: `HCLK_SDMMC`, `HCLK_SDIO`, `HCLK_EMMC`, `HCLK_OTG0`, ... , `HCLK_CIF1`, `HCLK_VEPU`, `HCLK_VDPU`, `HCLK_HDMI`.
- `soft-reset indices`: 113 definitions, numeric span `2`-`143`; examples: `SRST_MCORE`, `SRST_CORE0`, `SRST_CORE1`, `SRST_MCORE_DBG`, ... , `SRST_PTM1`, `SRST_PTM1_ATB`, `SRST_CTM`, `SRST_TS`.

Representative exported names: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `CORE_PERI`, `CORE_L2C`, `ARMCLK`, ... , `SRST_PTM_CORE1`, `SRST_PTM0`, `SRST_PTM0_ATB`, `SRST_PTM1`, `SRST_PTM1_ATB`, `SRST_CTM`, `SRST_TS`.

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
