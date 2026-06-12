# Research: sources/linux/include/dt-bindings/reset/mt8186-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the MediaTek MT8186 SoC reset controller blocks. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 41 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_MT8186`. The first exported symbol is `MT8186_TOPRGU_INFRA_SW_RST` and the last is `MT8186_INFRA_PTP_CTRL_RST`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 25 exported defines were parsed; 25 have literal numeric values spanning 0..23 with 22 unique value(s) and 2 gap(s). The exported symbols are concentrated in these namespace/family groups: `MT8186_TOPRGU` (22), `MT8186_INFRA` (2), `MT8186_MMSYS` (1).

Key families in this file:
- `MT8186_TOPRGU`: 22 defines, values 0..23; examples `MT8186_TOPRGU_INFRA_SW_RST`, `MT8186_TOPRGU_MM_SW_RST`, `MT8186_TOPRGU_MFG_SW_RST`.
- `MT8186_INFRA`: 2 defines, values 0..1; examples `MT8186_INFRA_THERMAL_CTRL_RST`, `MT8186_INFRA_PTP_CTRL_RST`.
- `MT8186_MMSYS`: 1 defines, values 19..19; examples `MT8186_MMSYS_SW0_RST_B_DISP_DSI0`.

Duplicate numeric groups include `MT8186_TOPRGU_INFRA_SW_RST`, `MT8186_INFRA_THERMAL_CTRL_RST`; `MT8186_TOPRGU_MM_SW_RST`, `MT8186_INFRA_PTP_CTRL_RST`; `MT8186_TOPRGU_CAM_RAWA_SW_RST`, `MT8186_MMSYS_SW0_RST_B_DISP_DSI0`. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
3 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. The numeric space has 2 gap(s), which is normal for hardware bit/register layouts but risky if renumbered casually. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
