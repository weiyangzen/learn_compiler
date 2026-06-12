# Research: sources/linux/include/dt-bindings/reset/starfive,jh7110-crg.h

## Purpose
This header defines devicetree-visible reset IDs for the starfive,jh7110-crg SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 214 lines and uses the include guard `__DT_BINDINGS_RESET_STARFIVE_JH7110_CRG_H__`. The first exported symbol is `JH7110_SYSRST_JTAG_APB` and the last is `JH7110_VOUTRST_END`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 186 exported defines were parsed; 186 have literal numeric values spanning 0..126 with 127 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `JH7110_SYSRST` (127), `JH7110_STGRST` (24), `JH7110_ISPRST` (13), `JH7110_VOUTRST` (13), `JH7110_AONRST` (9).

Key families in this file:
- `JH7110_SYSRST`: 127 defines, values 0..126; examples `JH7110_SYSRST_JTAG_APB`, `JH7110_SYSRST_SYSCON_APB`, `JH7110_SYSRST_IOMUX_APB`.
- `JH7110_STGRST`: 24 defines, values 0..23; examples `JH7110_STGRST_SYSCON`, `JH7110_STGRST_HIFI4_CORE`, `JH7110_STGRST_HIFI4_AXI`.
- `JH7110_ISPRST`: 13 defines, values 0..12; examples `JH7110_ISPRST_ISPV2_TOP_WRAPPER_P`, `JH7110_ISPRST_ISPV2_TOP_WRAPPER_C`, `JH7110_ISPRST_M31DPHY_HW`.
- `JH7110_VOUTRST`: 13 defines, values 0..12; examples `JH7110_VOUTRST_DC8200_AXI`, `JH7110_VOUTRST_DC8200_AHB`, `JH7110_VOUTRST_DC8200_CORE`.
- `JH7110_AONRST`: 9 defines, values 0..8; examples `JH7110_AONRST_GMAC0_AXI`, `JH7110_AONRST_GMAC0_AHB`, `JH7110_AONRST_IOMUX`.

Duplicate numeric groups include `JH7110_SYSRST_JTAG_APB`, `JH7110_AONRST_GMAC0_AXI`, `JH7110_STGRST_SYSCON`, `JH7110_ISPRST_ISPV2_TOP_WRAPPER_P`, `JH7110_VOUTRST_DC8200_AXI`; `JH7110_SYSRST_SYSCON_APB`, `JH7110_AONRST_GMAC0_AHB`, `JH7110_STGRST_HIFI4_CORE`, `JH7110_ISPRST_ISPV2_TOP_WRAPPER_C`, `JH7110_VOUTRST_DC8200_AHB`; `JH7110_SYSRST_IOMUX_APB`, `JH7110_AONRST_IOMUX`, `JH7110_STGRST_HIFI4_AXI`, `JH7110_ISPRST_M31DPHY_HW`, `JH7110_VOUTRST_DC8200_CORE`; `JH7110_SYSRST_BUS`, `JH7110_AONRST_PMU_APB`, `JH7110_STGRST_SEC_AHB`, `JH7110_ISPRST_M31DPHY_B09_AON`, `JH7110_VOUTRST_DSITX_DPI`; `JH7110_SYSRST_DEBUG`, `JH7110_AONRST_PMU_WKUP`, `JH7110_STGRST_E24_CORE`, `JH7110_ISPRST_VIN_APB`, `JH7110_VOUTRST_DSITX_APB`. Additional duplicate-value groups: 19. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
24 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
