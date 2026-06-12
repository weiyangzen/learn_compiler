# Research: sources/linux/include/dt-bindings/reset/mt8188-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the MediaTek MT8188 SoC reset controller blocks. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 116 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_MT8188`. The first exported symbol is `MT8188_TOPRGU_CONN_MCU_SW_RST` and the last is `MT8188_VDO1_RST_HDR_VDO_BE_DL_ASYNC`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 100 exported defines were parsed; 100 have literal numeric values spanning 0..53 with 54 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `MT8188_VDO1` (54), `MT8188_TOPRGU` (24), `MT8188_VDO0` (19), `MT8188_INFRA` (3).

Key families in this file:
- `MT8188_VDO1`: 54 defines, values 0..53; examples `MT8188_VDO1_RST_SMI_LARB2`, `MT8188_VDO1_RST_SMI_LARB3`, `MT8188_VDO1_RST_GALS`.
- `MT8188_TOPRGU`: 24 defines, values 0..24; examples `MT8188_TOPRGU_CONN_MCU_SW_RST`, `MT8188_TOPRGU_INFRA_GRST_SW_RST`, `MT8188_TOPRGU_IPU0_SW_RST`.
- `MT8188_VDO0`: 19 defines, values 0..18; examples `MT8188_VDO0_RST_DISP_OVL0`, `MT8188_VDO0_RST_FAKE_ENG0`, `MT8188_VDO0_RST_DISP_CCORR0`.
- `MT8188_INFRA`: 3 defines, values 0..2; examples `MT8188_INFRA_RST1_THERMAL_MCU_RST`, `MT8188_INFRA_RST1_THERMAL_CTRL_RST`, `MT8188_INFRA_RST3_PTP_CTRL_RST`.

Duplicate numeric groups include `MT8188_TOPRGU_CONN_MCU_SW_RST`, `MT8188_INFRA_RST1_THERMAL_MCU_RST`, `MT8188_VDO0_RST_DISP_OVL0`, `MT8188_VDO1_RST_SMI_LARB2`; `MT8188_TOPRGU_INFRA_GRST_SW_RST`, `MT8188_INFRA_RST1_THERMAL_CTRL_RST`, `MT8188_VDO0_RST_FAKE_ENG0`, `MT8188_VDO1_RST_SMI_LARB3`; `MT8188_TOPRGU_IPU0_SW_RST`, `MT8188_INFRA_RST3_PTP_CTRL_RST`, `MT8188_VDO0_RST_DISP_CCORR0`, `MT8188_VDO1_RST_GALS`; `MT8188_TOPRGU_IPU1_SW_RST`, `MT8188_VDO0_RST_DISP_MUTEX0`, `MT8188_VDO1_RST_FAKE_ENG0`; `MT8188_TOPRGU_IPU2_SW_RST`, `MT8188_VDO0_RST_DISP_GAMMA0`, `MT8188_VDO1_RST_FAKE_ENG1`. Additional duplicate-value groups: 19. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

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
