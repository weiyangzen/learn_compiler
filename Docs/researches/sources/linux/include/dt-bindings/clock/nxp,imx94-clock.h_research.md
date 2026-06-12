# Research: sources/linux/include/dt-bindings/clock/nxp,imx94-clock.h

## Purpose
Defines the small NXP i.MX94 display-mix clock binding surface, covering selector and LVDS gate IDs used by display consumers.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `__DT_BINDINGS_CLOCK_IMX94_H`. It exports 2 public `#define` constants. The main macro families are `IMX94_CLK` (2). Numeric/domain summary: clocks: 0-0 across 2 macros.

Representative exported IDs:
- clocks: `IMX94_CLK_DISPMIX_CLK_SEL`=0, `IMX94_CLK_DISPMIX_LVDS_CLK_GATE`=0

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/nxp,imx94-clock.h`.
