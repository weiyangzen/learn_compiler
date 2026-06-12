# Research: sources/linux/include/dt-bindings/clock/rk3288-cru.h

## Purpose
This header defines the Rockchip RK3288 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `343` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3288_H`).
- Declared includes: None declared in this header.
- Main definition groups: `core clocks`, `sclk gates (special clocks)`, `aclk gates`, `pclk gates`, `hclk gates`, `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 167, `SCLK` 66, `PCLK` 52, `HCLK` 31, `ACLK` 19, `PLL` 5, `DCLK` 2, `ARMCLK` 1.
- Numeric shape: Parsed integer IDs span `0` through `478` across 343 numeric constants; visible gaps: 41, 143, 155-158, 172-173, 184-185, 211-319, 372-447.

Section details:
- `core clocks`: 6 definitions, numeric span `1`-`6`; examples: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `PLL_NPLL`, `ARMCLK`.
- `sclk gates (special clocks)`: 68 definitions, numeric span `64`-`191`; examples: `SCLK_GPU`, `SCLK_SPI0`, `SCLK_SPI1`, `SCLK_SPI2`, ... , `SCLK_MAC`, `SCLK_MACREF_OUT`, `DCLK_VOP0`, `DCLK_VOP1`.
- `aclk gates`: 19 definitions, numeric span `192`-`210`; examples: `ACLK_GPU`, `ACLK_DMAC1`, `ACLK_DMAC2`, `ACLK_MMU`, ... , `ACLK_HEVC`, `ACLK_VCODEC`, `ACLK_CPU`, `ACLK_PERI`.
- `pclk gates`: 52 definitions, numeric span `320`-`371`; examples: `PCLK_GPIO0`, `PCLK_GPIO1`, `PCLK_GPIO2`, `PCLK_GPIO3`, ... , `PCLK_WDT`, `PCLK_EFUSE256`, `PCLK_EFUSE1024`, `PCLK_ISP_IN`.
- `hclk gates`: 31 definitions, numeric span `448`-`478`; examples: `HCLK_GPS`, `HCLK_OTG0`, `HCLK_USBHOST0`, `HCLK_USBHOST1`, ... , `HCLK_HEVC`, `HCLK_VCODEC`, `HCLK_CPU`, `HCLK_PERI`.
- `soft-reset indices`: 167 definitions, numeric span `0`-`191`; examples: `SRST_CORE0`, `SRST_CORE1`, `SRST_CORE2`, `SRST_CORE3`, ... , `SRST_TSP`, `SRST_TSP_CLKIN0`, `SRST_TSP_CLKIN1`, `SRST_TSP_27M`.

Representative exported names: `PLL_APLL`, `PLL_DPLL`, `PLL_CPLL`, `PLL_GPLL`, `PLL_NPLL`, `ARMCLK`, `SCLK_GPU`, ... , `SRST_UART4`, `SRST_SIMC`, `SRST_PS2C`, `SRST_TSP`, `SRST_TSP_CLKIN0`, `SRST_TSP_CLKIN1`, `SRST_TSP_27M`.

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
