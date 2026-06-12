# Research: sources/linux/include/dt-bindings/reset/qcom,ipq9574-nsscc.h

## Purpose
This header defines devicetree-visible reset IDs for the Qualcomm ipq9574-nsscc network subsystem clock/reset controller (NSSCC). It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 134 lines and uses the include guard `_DT_BINDINGS_RESET_IPQ_NSSCC_9574_H`. The first exported symbol is `EDMA_HW_RESET` and the last is `NSSPORT6_RESET`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 124 exported defines were parsed; 124 have literal numeric values spanning 0..123 with 124 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `UNIPHY` (18), `NSSNOC` (15), `NSS` (10), `PPE` (7), `NC` (4), `UBI3` (3).

Key families in this file:
- `UNIPHY`: 18 defines, values 84..117; examples `UNIPHY_PORT1_RX_ARES`, `UNIPHY_PORT1_TX_ARES`, `UNIPHY_PORT2_RX_ARES`.
- `NSSNOC`: 15 defines, values 18..83; examples `NSSNOC_NSS_CSR_ARES`, `NSSNOC_PPE_ARES`, `NSSNOC_PPE_CFG_ARES`.
- `NSS`: 10 defines, values 1..19; examples `NSS_CC_CE_BCR`, `NSS_CC_CLC_BCR`, `NSS_CC_EIP197_BCR`.
- `PPE`: 7 defines, values 20..108; examples `PPE_BTQ_ARES`, `PPE_IPE_ARES`, `PPE_ARES`.
- `NC`: 4 defines, values 56..62; examples `NC_AXI0_ARES`, `NC_AXI1_ARES`, `NC_AXI2_ARES`.
- `PORT1`: 3 defines, values 29..97; examples `PORT1_MAC_ARES`, `PORT1_RX_ARES`, `PORT1_TX_ARES`.
- `PORT2`: 3 defines, values 30..99; examples `PORT2_MAC_ARES`, `PORT2_RX_ARES`, `PORT2_TX_ARES`.
- `PORT3`: 3 defines, values 31..101; examples `PORT3_MAC_ARES`, `PORT3_RX_ARES`, `PORT3_TX_ARES`.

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
