# Research: sources/linux/include/dt-bindings/clock/nxp,imx95-clock.h

## Purpose
Defines NXP i.MX95 block-local clock IDs for VPU, camera, display mix, and network-controller mix consumers. Numeric IDs restart per block namespace.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `__DT_BINDINGS_CLOCK_IMX95_H`. It exports 17 public `#define` constants. The main macro families are `IMX95_CLK` (17). Numeric/domain summary: clocks: 0-4 across 17 macros.

Representative exported IDs:
- clocks: `IMX95_CLK_VPUBLK_WAVE`=0, `IMX95_CLK_VPUBLK_JPEG_ENC`=1, `IMX95_CLK_VPUBLK_JPEG_DEC`=2, `IMX95_CLK_DISPMIX_ENG1_SEL`=1, `IMX95_CLK_NETCMIX_ENETC0_RMII`=0, `IMX95_CLK_NETCMIX_ENETC1_RMII`=1

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/nxp,imx95-clock.h`.
