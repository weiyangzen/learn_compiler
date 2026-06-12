# Research: sources/linux/include/dt-bindings/clock/rk3228-cru.h

## Purpose
This header defines the Rockchip RK3228 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `253` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3228_H`).
- Declared includes: None declared in this header.
- Main definition groups: `core clocks`, `sclk gates (special clocks)`, `dclk gates`, `aclk gates`, `pclk gates`, `hclk gates`, `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 126, `SCLK` 50, `HCLK` 28, `PCLK` 25, `ACLK` 17, `PLL` 4, `DCLK` 2, `ARMCLK` 1.
- Numeric shape: Parsed integer IDs span `0` through `478` across 253 numeric constants; visible gaps: 16-17, 47, 50, 57, 59-62, 66, 145-189, 192-193 ....

Section details:
- `core clocks`: 5 definitions, numeric span `1`-`5`; examples: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `ARMCLK`.
- `sclk gates (special clocks)`: 50 definitions, numeric span `65`-`144`; examples: `SCLK_SPI0`, `SCLK_NANDC`, `SCLK_SDMMC`, `SCLK_SDIO`, ... , `SCLK_WIFI`, `SCLK_OTGPHY0`, `SCLK_OTGPHY1`, `SCLK_HDMI_PHY`.
- `dclk gates`: 2 definitions, numeric span `190`-`191`; examples: `DCLK_VOP`, `DCLK_HDMI_PHY`.
- `aclk gates`: 17 definitions, numeric span `194`-`213`; examples: `ACLK_DMAC`, `ACLK_CPU`, `ACLK_VPU_PRE`, `ACLK_RKVDEC_PRE`, ... , `ACLK_PERI`, `ACLK_VOP`, `ACLK_GMAC`, `ACLK_GPU`.
- `pclk gates`: 25 definitions, numeric span `320`-`367`; examples: `PCLK_GPIO0`, `PCLK_GPIO1`, `PCLK_GPIO2`, `PCLK_GPIO3`, ... , `PCLK_PERI`, `PCLK_HDMI_CTRL`, `PCLK_HDMI_PHY`, `PCLK_GMAC`.
- `hclk gates`: 28 definitions, numeric span `442`-`478`; examples: `HCLK_I2S0_8CH`, `HCLK_I2S1_8CH`, `HCLK_I2S2_2CH`, `HCLK_SPDIF_8CH`, ... , `HCLK_TSP`, `HCLK_M_CRYPTO`, `HCLK_S_CRYPTO`, `HCLK_PERI`.
- `soft-reset indices`: 126 definitions, numeric span `0`-`141`; examples: `SRST_CORE0_PO`, `SRST_CORE1_PO`, `SRST_CORE2_PO`, `SRST_CORE3_PO`, ... , `SRST_VIO_H2P`, `SRST_HDMIPHY`, `SRST_VDAC`, `SRST_TIMER_6CH_P`.

Representative exported names: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `ARMCLK`, `SCLK_SPI0`, `SCLK_NANDC`, ... , `SRST_TIMER3`, `SRST_TIMER4`, `SRST_TIMER5`, `SRST_VIO_H2P`, `SRST_HDMIPHY`, `SRST_VDAC`, `SRST_TIMER_6CH_P`.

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
