# Research: sources/linux/include/dt-bindings/reset/mt8192-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the MediaTek MT8192 SoC reset controller blocks. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 41 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_MT8192`. The first exported symbol is `MT8192_TOPRGU_MM_SW_RST` and the last is `MT8192_INFRA_RST4_THERM_CTRL_MCU_SWRST`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 24 exported defines were parsed; 24 have literal numeric values spanning 0..23 with 18 unique value(s) and 5 gap(s). The exported symbols are concentrated in these namespace/family groups: `MT8192_TOPRGU` (18), `MT8192_INFRA` (5), `MT8192_MMSYS` (1).

Key families in this file:
- `MT8192_TOPRGU`: 18 defines, values 1..23; examples `MT8192_TOPRGU_MM_SW_RST`, `MT8192_TOPRGU_MFG_SW_RST`, `MT8192_TOPRGU_VENC_SW_RST`.
- `MT8192_INFRA`: 5 defines, values 0..4; examples `MT8192_INFRA_RST0_THERM_CTRL_SWRST`, `MT8192_INFRA_RST2_PEXTP_PHY_SWRST`, `MT8192_INFRA_RST3_THERM_CTRL_PTP_SWRST`.
- `MT8192_MMSYS`: 1 defines, values 15..15; examples `MT8192_MMSYS_SW0_RST_B_DISP_DSI0`.

Duplicate numeric groups include `MT8192_TOPRGU_MM_SW_RST`, `MT8192_INFRA_RST2_PEXTP_PHY_SWRST`; `MT8192_TOPRGU_MFG_SW_RST`, `MT8192_INFRA_RST3_THERM_CTRL_PTP_SWRST`; `MT8192_TOPRGU_VENC_SW_RST`, `MT8192_INFRA_RST4_PCIE_TOP_SWRST`; `MT8192_TOPRGU_VDEC_SW_RST`, `MT8192_INFRA_RST4_THERM_CTRL_MCU_SWRST`; `MT8192_TOPRGU_IPU1_SW_RST`, `MT8192_MMSYS_SW0_RST_B_DISP_DSI0`. Additional duplicate-value groups: 1. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
6 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. The numeric space has 5 gap(s), which is normal for hardware bit/register layouts but risky if renumbered casually. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
