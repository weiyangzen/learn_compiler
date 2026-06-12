# Research: sources/linux/include/dt-bindings/reset/qcom,gcc-ipq806x.h

## Purpose
This header defines devicetree-visible reset IDs for the Qualcomm gcc-ipq806x global clock/reset controller (GCC). It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 172 lines and uses the include guard `_DT_BINDINGS_RESET_IPQ_806X_H`. The first exported symbol is `QDSS_STM_RESET` and the last is `CRYPTO_AHB_RESET`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 162 exported defines were parsed; 162 have literal numeric values spanning 0..161 with 162 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `NSS` (29), `PCIE` (22), `SFAB` (19), `USB30` (11), `UBI32` (8), `QDSS` (7).

Key families in this file:
- `NSS`: 29 defines, values 128..156; examples `NSS_CH0_RST_RX_CLK_N_RESET`, `NSS_CH0_RST_TX_CLK_N_RESET`, `NSS_CH0_RST_RX_125M_N_RESET`.
- `PCIE`: 22 defines, values 22..99; examples `PCIE_EXT_RESET`, `PCIE_PHY_RESET`, `PCIE_PCI_RESET`.
- `SFAB`: 19 defines, values 6..101; examples `SFAB_ADM0_M0_RESET`, `SFAB_ADM0_M1_RESET`, `SFAB_ADM0_M2_RESET`.
- `USB30`: 11 defines, values 102..112; examples `USB30_0_PORT2_HS_PHY_RESET`, `USB30_0_MASTER_RESET`, `USB30_0_SLEEP_RESET`.
- `UBI32`: 8 defines, values 115..122; examples `UBI32_CORE1_CLKRST_CLAMP_RESET`, `UBI32_CORE1_CLAMP_RESET`, `UBI32_CORE1_AHB_RESET`.
- `AFAB`: 7 defines, values 1..31; examples `AFAB_SMPSS_S_RESET`, `AFAB_SMPSS_M1_RESET`, `AFAB_SMPSS_M0_RESET`.
- `QDSS`: 7 defines, values 0..19; examples `QDSS_STM_RESET`, `QDSS_CLKS_SW_RESET`, `QDSS_POR_RESET`.
- `ADM0`: 5 defines, values 9..13; examples `ADM0_C2_RESET`, `ADM0_C1_RESET`, `ADM0_C0_RESET`.

No duplicate literal numeric values were detected across the parsed defines. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
The values are mostly dense; the main compatibility risk is any renumbering because devicetree ABI consumers treat these constants as stable. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
