# Research: sources/linux/include/dt-bindings/clock/rk3188-cru.h

## Purpose
This header defines the Rockchip RK3188 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `27` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3188_H`).
- Declared includes: `<dt-bindings/clock/rk3188-cru-common.h>`
- Main definition groups: `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 27.
- Numeric shape: Parsed integer IDs span `0` through `124` across 27 numeric constants; visible gaps: 2-4, 7-9, 12-15, 17-22, 26-28, 30, 32-35, 38-66 ....

Section details:
- `soft-reset indices`: 27 definitions, numeric span `0`-`124`; examples: `SRST_PTM_CORE2`, `SRST_PTM_CORE3`, `SRST_CORE2`, `SRST_CORE3`, ... , `SRST_CTI2_APB`, `SRST_GPU_BRIDGE`, `SRST_CTI3`, `SRST_CTI3_APB`.

Representative exported names: `SRST_PTM_CORE2`, `SRST_PTM_CORE3`, `SRST_CORE2`, `SRST_CORE3`, `SRST_CORE2_DBG`, `SRST_CORE3_DBG`, `SRST_TIMER2`, ... , `SRST_PTM2_ATB`, `SRST_HSIC`, `SRST_CTI2`, `SRST_CTI2_APB`, `SRST_GPU_BRIDGE`, `SRST_CTI3`, `SRST_CTI3_APB`.

## Control Flow
There is no runtime control flow in this header. During preprocessing, consumers include the file, the include guard prevents duplicate expansion, and the numeric macros become literal IDs in device-tree sources or in C tables. Runtime behavior is driven by the matching clock/reset provider driver that interprets these IDs after a DTS/DTB consumer passes them through common clock, reset, or power-domain framework calls.

## Dependencies
- C preprocessor support for include guards and integer macro expansion.
- Linux device-tree binding conventions for clock, reset, and power-domain specifier cells.
- Matching provider-side driver tables that use the same numeric IDs as this header.
- Local declarations explicitly include other binding contracts listed above. This report only records the dependency edge and does not inspect nonlisted headers.

## Integration Points
- Device-tree source files include this header to write symbolic clock/reset IDs instead of raw integers.
- Clock-controller drivers use the same constants, or arrays indexed by these constants, to register provider outputs with the Linux common clock framework.
- Reset-controller and power-domain consumers use the reset/domain groups when this header defines them; absent groups mean the file only contributes clock IDs.
- The binding is part of the kernel UAPI-like DTS ABI: compiled DTBs may outlive a kernel build, so stable numbering is the integration contract.

## Risks
- The numeric values are ABI: renumbering, reusing a removed slot, or changing section ordering can break existing DTS/DTB users even when the C preprocessor still compiles.
- The file depends on included binding headers; consumers need those include paths available, and inherited IDs must not collide with local extension IDs.
- Rockchip CRU headers use separated numeric bands for PLLs, SCLK/ACLK/PCLK/HCLK gates, and resets; filling apparent gaps without checking provider tables can collide with reserved hardware indices.

## Test/Build Signals
- A useful build signal is successful preprocessing of DTS files and C drivers that include this header; because it is macro-only, there is no runtime control path inside the header itself.
- Binding-schema validation can catch misspelled constants indirectly when DTS examples or board files include the header and use these IDs in clock/reset specifiers.
- Include-path coverage matters: a compile that cannot resolve the declared include proves the binding dependency is broken before any driver probe runs.
- For Rockchip CRU headers, boot tests that exercise UART, MMC, display/video, and reset consumers give practical coverage for the major ID bands.
