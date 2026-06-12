# Research: sources/linux/include/dt-bindings/reset/mt8195-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the MediaTek MT8195 SoC reset controller blocks. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 83 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_MT8195`. The first exported symbol is `MT8195_TOPRGU_CONN_MCU_SW_RST` and the last is `MT8195_VDOSYS1_SW1_RST_B_HDR_VDO_BE_DL_ASYNC`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 66 exported defines were parsed; 66 have literal numeric values spanning 0..55 with 43 unique value(s) and 1 gap(s). The exported symbols are concentrated in these namespace/family groups: `MT8195_VDOSYS1` (43), `MT8195_TOPRGU` (17), `MT8195_INFRA` (6).

Key families in this file:
- `MT8195_VDOSYS1`: 43 defines, values 0..55; examples `MT8195_VDOSYS1_SW0_RST_B_SMI_LARB2`, `MT8195_VDOSYS1_SW0_RST_B_SMI_LARB3`, `MT8195_VDOSYS1_SW0_RST_B_GALS`.
- `MT8195_TOPRGU`: 17 defines, values 0..23; examples `MT8195_TOPRGU_CONN_MCU_SW_RST`, `MT8195_TOPRGU_INFRA_GRST_SW_RST`, `MT8195_TOPRGU_APU_SW_RST`.
- `MT8195_INFRA`: 6 defines, values 0..5; examples `MT8195_INFRA_RST0_THERM_CTRL_SWRST`, `MT8195_INFRA_RST3_THERM_CTRL_PTP_SWRST`, `MT8195_INFRA_RST4_THERM_CTRL_MCU_SWRST`.

Duplicate numeric groups include `MT8195_TOPRGU_CONN_MCU_SW_RST`, `MT8195_INFRA_RST0_THERM_CTRL_SWRST`, `MT8195_VDOSYS1_SW0_RST_B_SMI_LARB2`; `MT8195_TOPRGU_INFRA_GRST_SW_RST`, `MT8195_INFRA_RST3_THERM_CTRL_PTP_SWRST`, `MT8195_VDOSYS1_SW0_RST_B_SMI_LARB3`; `MT8195_TOPRGU_APU_SW_RST`, `MT8195_INFRA_RST4_THERM_CTRL_MCU_SWRST`, `MT8195_VDOSYS1_SW0_RST_B_GALS`; `MT8195_INFRA_RST2_PCIE_P0_SWRST`, `MT8195_VDOSYS1_SW0_RST_B_FAKE_ENG0`; `MT8195_INFRA_RST2_PCIE_P1_SWRST`, `MT8195_VDOSYS1_SW0_RST_B_FAKE_ENG1`. Additional duplicate-value groups: 14. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
19 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. The numeric space has 1 gap(s), which is normal for hardware bit/register layouts but risky if renumbered casually. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
