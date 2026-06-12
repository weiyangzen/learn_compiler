# Research: sources/linux/include/dt-bindings/reset/rockchip,rk3588-cru.h

## Purpose
This header defines devicetree-visible reset IDs for the Rockchip RK3588 clock/reset unit (CRU). It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 795 lines and uses the include guard `_DT_BINDINGS_RESET_ROCKCHIP_RK3588_H`. The first exported symbol is `SRST_A_TOP_BIU` and the last is `SCMI_SRST_TRNG_S`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 692 exported defines were parsed; 692 have literal numeric values spanning 0..660 with 661 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `SRST` (661), `SCMI_SRST` (31).

Key families in this file:
- `SRST`: 661 defines, values 0..660; examples `SRST_A_TOP_BIU`, `SRST_P_TOP_BIU`, `SRST_P_CSIPHY0`.
- `SCMI_SRST`: 31 defines, values 10..54; examples `SCMI_SRST_A_SECURE_NS_BIU`, `SCMI_SRST_H_SECURE_NS_BIU`, `SCMI_SRST_A_SECURE_S_BIU`.

Duplicate numeric groups include `SRST_A_TOP_M300_BIU`, `SCMI_SRST_A_SECURE_NS_BIU`; `SRST_USBDP_COMBO_PHY0_INIT`, `SCMI_SRST_H_SECURE_NS_BIU`; `SRST_USBDP_COMBO_PHY0_CMN`, `SCMI_SRST_A_SECURE_S_BIU`; `SRST_USBDP_COMBO_PHY0_LANE`, `SCMI_SRST_H_SECURE_S_BIU`; `SRST_USBDP_COMBO_PHY0_PCS`, `SCMI_SRST_P_SECURE_S_BIU`. Additional duplicate-value groups: 26. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
31 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
