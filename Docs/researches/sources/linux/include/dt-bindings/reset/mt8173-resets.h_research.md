# Research: sources/linux/include/dt-bindings/reset/mt8173-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the MediaTek MT8173 SoC reset controller blocks. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 57 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_MT8173`. The first exported symbol is `MT8173_INFRA_EMI_REG_RST` and the last is `MT8173_PERI_SPI0_SW_RST`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 41 exported defines were parsed; 41 have literal numeric values spanning 0..47 with 35 unique value(s) and 6 gap(s). The exported symbols are concentrated in these namespace/family groups: `MT8173_PERI` (22), `MT8173_INFRA` (18), `MT8173_MMSYS` (1).

Key families in this file:
- `MT8173_PERI`: 22 defines, values 0..33; examples `MT8173_PERI_UART0_SW_RST`, `MT8173_PERI_UART1_SW_RST`, `MT8173_PERI_UART2_SW_RST`.
- `MT8173_INFRA`: 18 defines, values 0..47; examples `MT8173_INFRA_EMI_REG_RST`, `MT8173_INFRA_DRAMC0_A0_RST`, `MT8173_INFRA_APCIRQ_EINT_RST`.
- `MT8173_MMSYS`: 1 defines, values 25..25; examples `MT8173_MMSYS_SW0_RST_B_DISP_DSI0`.

Duplicate numeric groups include `MT8173_INFRA_EMI_REG_RST`, `MT8173_PERI_UART0_SW_RST`; `MT8173_INFRA_DRAMC0_A0_RST`, `MT8173_PERI_UART1_SW_RST`; `MT8173_INFRA_APCIRQ_EINT_RST`, `MT8173_PERI_UART3_SW_RST`; `MT8173_INFRA_APXGPT_RST`, `MT8173_PERI_IRRX_SW_RST`; `MT8173_INFRA_MPIP_RST`, `MT8173_PERI_PWM_SW_RST`. Additional duplicate-value groups: 1. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
6 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. The numeric space has 6 gap(s), which is normal for hardware bit/register layouts but risky if renumbered casually. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
