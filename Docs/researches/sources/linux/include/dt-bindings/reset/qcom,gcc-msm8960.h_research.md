# Research: sources/linux/include/dt-bindings/reset/qcom,gcc-msm8960.h

## Purpose
This header defines devicetree-visible reset IDs for the Qualcomm gcc-msm8960 global clock/reset controller (GCC). It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 126 lines and uses the include guard `_DT_BINDINGS_RESET_MSM_GCC_8960_H`. The first exported symbol is `SFAB_MSS_Q6_SW_RESET` and the last is `GSS_RESET`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 116 exported defines were parsed; 116 have literal numeric values spanning 0..115 with 116 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `SFAB` (22), `PCIE` (9), `USB` (8), `QDSS` (7), `AFAB` (7), `DFAB` (6).

Key families in this file:
- `SFAB`: 22 defines, values 0..111; examples `SFAB_MSS_Q6_SW_RESET`, `SFAB_MSS_Q6_FW_RESET`, `SFAB_ADM0_M0_RESET`.
- `PCIE`: 9 defines, values 22..108; examples `PCIE_A_RESET`, `PCIE_AUX_RESET`, `PCIE_H_RESET`.
- `USB`: 8 defines, values 64..101; examples `USB_HS1_RESET`, `USB_HSIC_RESET`, `USB_FS1_XCVR_RESET`.
- `AFAB`: 7 defines, values 3..33; examples `AFAB_SMPSS_S_RESET`, `AFAB_SMPSS_M1_RESET`, `AFAB_SMPSS_M0_RESET`.
- `QDSS`: 7 defines, values 2..21; examples `QDSS_STM_RESET`, `QDSS_CLKS_SW_RESET`, `QDSS_POR_RESET`.
- `DFAB`: 6 defines, values 36..63; examples `DFAB_SFAB_M_RESET`, `DFAB_SWAY0_RESET`, `DFAB_SWAY1_RESET`.
- `ADM0`: 5 defines, values 11..15; examples `ADM0_C2_RESET`, `ADM0_C1_RESET`, `ADM0_C0_RESET`.
- `SATA`: 5 defines, values 89..112; examples `SATA_H_RESET`, `SATA_RXOOB_RESE`, `SATA_PMALIVE_RESET`.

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
