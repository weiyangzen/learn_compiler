# Research: sources/linux/include/dt-bindings/reset/qcom,mmcc-msm8960.h

## Purpose
This header defines devicetree-visible reset IDs for the Qualcomm mmcc-msm8960 multimedia clock/reset controller (MMCC). It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 93 lines and uses the include guard `_DT_BINDINGS_RESET_MSM_MMCC_8960_H`. The first exported symbol is `VPE_AXI_RESET` and the last is `VCAP_RESET`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 83 exported defines were parsed; 83 have literal numeric values spanning 0..82 with 83 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `SMMU` (13), `CSI` (6), `VCODEC` (5), `VFE` (4), `FAB` (4), `MDP` (4).

Key families in this file:
- `SMMU`: 13 defines, values 13..77; examples `SMMU_GFX3D_ABH_RESET`, `SMMU_VPE_AHB_RESET`, `SMMU_VFE_AHB_RESET`.
- `CSI`: 6 defines, values 26..80; examples `CSI_AHB_RESET`, `CSI_PIX1_RESET`, `CSI_RDI1_RESET`.
- `VCODEC`: 5 defines, values 5..66; examples `VCODEC_AXI_RESET`, `VCODEC_AXI_A_RESET`, `VCODEC_AXI_B_RESET`.
- `FAB`: 4 defines, values 9..12; examples `FAB_S3_AXI_RESET`, `FAB_S2_AXI_RESET`, `FAB_S1_AXI_RESET`.
- `MDP`: 4 defines, values 39..68; examples `MDP_AHB_RESET`, `MDP_RESET`, `MDP_TV_RESET`.
- `VCAP`: 4 defines, values 76..82; examples `VCAP_AXI_RESET`, `VCAP_AHB_RESET`, `VCAP_NPL_RESET`.
- `VFE`: 4 defines, values 3..57; examples `VFE_AXI_RESET`, `VFE_AHB_RESET`, `VFE_CSI_RESET`.
- `DSI`: 3 defines, values 36..65; examples `DSI_M_AHB_RESET`, `DSI_S_AHB_RESET`, `DSI_RESET`.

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
