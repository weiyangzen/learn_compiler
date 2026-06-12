# Research: sources/linux/include/dt-bindings/reset/spacemit,k3-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the spacemit,k3-resets SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 195 lines and uses the include guard `_DT_BINDINGS_RESET_SPACEMIT_K3_RESETS_H_`. The first exported symbol is `RESET_MPMU_WDT` and the last is `RESET_DCIU_AXIDMA7`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 178 exported defines were parsed; 178 have literal numeric values spanning 0..95 with 96 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `RESET_APMU` (96), `RESET_APBC` (67), `RESET_DCIU` (12), `RESET_MPMU` (2), `RESET_IPC` (1).

Key families in this file:
- `RESET_APMU`: 96 defines, values 0..95; examples `RESET_APMU_CSI`, `RESET_APMU_CCIC2PHY`, `RESET_APMU_CCIC3PHY`.
- `RESET_APBC`: 67 defines, values 0..67; examples `RESET_APBC_UART0`, `RESET_APBC_UART2`, `RESET_APBC_UART3`.
- `RESET_DCIU`: 12 defines, values 0..11; examples `RESET_DCIU_HDMA`, `RESET_DCIU_DMA350`, `RESET_DCIU_DMA350_0`.
- `RESET_MPMU`: 2 defines, values 0..1; examples `RESET_MPMU_WDT`, `RESET_MPMU_RIPC`.
- `RESET_IPC`: 1 defines, values 62..62; examples `RESET_IPC_AP2AUD`.

Duplicate numeric groups include `RESET_MPMU_WDT`, `RESET_APBC_UART0`, `RESET_APMU_CSI`, `RESET_DCIU_HDMA`; `RESET_MPMU_RIPC`, `RESET_APBC_UART2`, `RESET_APMU_CCIC2PHY`, `RESET_DCIU_DMA350`; `RESET_APBC_UART3`, `RESET_APMU_CCIC3PHY`, `RESET_DCIU_DMA350_0`; `RESET_APBC_UART4`, `RESET_APMU_ISP_CIBUS`, `RESET_DCIU_DMA350_1`; `RESET_APBC_UART5`, `RESET_APMU_DSI_ESC`, `RESET_DCIU_AXIDMA0`. Additional duplicate-value groups: 63. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
68 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
