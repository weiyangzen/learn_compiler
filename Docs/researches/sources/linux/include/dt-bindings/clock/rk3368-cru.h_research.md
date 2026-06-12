# Research: sources/linux/include/dt-bindings/clock/rk3368-cru.h

## Purpose
This header defines the Rockchip RK3368 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `347` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3368_H`).
- Declared includes: None declared in this header.
- Main definition groups: `core clocks`, `sclk gates (special clocks)`, `aclk gates`, `pclk gates`, `hclk gates`, `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 181, `SCLK` 63, `PCLK` 47, `HCLK` 28, `ACLK` 18, `PLL` 6, `ARMCLKB` 1, `ARMCLKL` 1.
- Numeric shape: Parsed integer IDs span `0` through `478` across 347 numeric constants; visible gaps: 12-13, 16-17, 22, 27, 37-40, 51-54, 70, 92 ....

Section details:
- `core clocks`: 8 definitions, numeric span `1`-`8`; examples: `PLL_APLLB`, `PLL_APLLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `PLL_NPLL`, `ARMCLKB`, `ARMCLKL`.
- `sclk gates (special clocks)`: 65 definitions, numeric span `64`-`191`; examples: `SCLK_GPU_CORE`, `SCLK_SPI0`, `SCLK_SPI1`, `SCLK_SPI2`, ... , `SCLK_TIMER15`, `SCLK_VIP_OUT`, `DCLK_VOP`, `MCLK_CRYPTO`.
- `aclk gates`: 18 definitions, numeric span `192`-`210`; examples: `ACLK_GPU_MEM`, `ACLK_GPU_CFG`, `ACLK_DMAC_BUS`, `ACLK_DMAC_PERI`, ... , `ACLK_VIO1_NOC`, `ACLK_VIDEO`, `ACLK_BUS`, `ACLK_PERI`.
- `pclk gates`: 47 definitions, numeric span `320`-`371`; examples: `PCLK_GPIO0`, `PCLK_GPIO1`, `PCLK_GPIO2`, `PCLK_GPIO3`, ... , `PCLK_WDT`, `PCLK_EFUSE256`, `PCLK_DPHYRX`, `PCLK_DPHYTX0`.
- `hclk gates`: 28 definitions, numeric span `448`-`478`; examples: `HCLK_SFC`, `HCLK_OTG0`, `HCLK_HOST0`, `HCLK_HOST1`, ... , `HCLK_VIO_HDCPMMU`, `HCLK_VIDEO`, `HCLK_BUS`, `HCLK_PERI`.
- `soft-reset indices`: 181 definitions, numeric span `0`-`237`; examples: `SRST_CORE_B0`, `SRST_CORE_B1`, `SRST_CORE_B2`, `SRST_CORE_B3`, ... , `SRST_TIMER14`, `SRST_TIMER15`, `SRST_TIMER0_APB`, `SRST_TIMER1_APB`.

Representative exported names: `PLL_APLLB`, `PLL_APLLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `PLL_NPLL`, `ARMCLKB`, ... , `SRST_TIMER11`, `SRST_TIMER12`, `SRST_TIMER13`, `SRST_TIMER14`, `SRST_TIMER15`, `SRST_TIMER0_APB`, `SRST_TIMER1_APB`.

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
