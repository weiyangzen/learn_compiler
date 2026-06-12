# Research: sources/linux/include/dt-bindings/reset/qcom,sar2130p-gpucc.h

## Purpose
This header defines devicetree-visible reset IDs for the Qualcomm sar2130p-gpucc GPU clock/reset controller. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 14 lines and uses the include guard `_DT_BINDINGS_RESET_QCOM_GPU_CC_SAR2130P_H`. The first exported symbol is `GPUCC_GPU_CC_GX_BCR` and the last is `GPUCC_GPU_CC_GX_ACD_IROOT_BCR`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 3 exported defines were parsed; 3 have literal numeric values spanning 0..2 with 3 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `GPUCC_GPU` (3).

Key families in this file:
- `GPUCC_GPU`: 3 defines, values 0..2; examples `GPUCC_GPU_CC_GX_BCR`, `GPUCC_GPU_CC_ACD_BCR`, `GPUCC_GPU_CC_GX_ACD_IROOT_BCR`.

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
