# Research: sources/linux/include/dt-bindings/reset/realtek,rtd1295.h

## Purpose
This header defines devicetree-visible reset IDs for the realtek,rtd1295 SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 114 lines and uses the include guard `DT_BINDINGS_RESET_RTD1295_H`. The first exported symbol is `RTD1295_RSTN_MISC` and the last is `RTD1295_ISO_RSTN_CBUS`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 94 exported defines were parsed; 94 have literal numeric values spanning 0..31 with 32 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `RTD1295_RSTN` (81), `RTD1295_ISO` (13).

Key families in this file:
- `RTD1295_RSTN`: 81 defines, values 0..31; examples `RTD1295_RSTN_MISC`, `RTD1295_RSTN_NAT`, `RTD1295_RSTN_USB3_PHY0_POW`.
- `RTD1295_ISO`: 13 defines, values 1..13; examples `RTD1295_ISO_RSTN_IR`, `RTD1295_ISO_RSTN_CEC0`, `RTD1295_ISO_RSTN_CEC1`.

Duplicate numeric groups include `RTD1295_RSTN_MISC`, `RTD1295_RSTN_ACPU`, `RTD1295_RSTN_SB2`, `RTD1295_RSTN_DCPHY_CRT`; `RTD1295_RSTN_NAT`, `RTD1295_RSTN_JPEG`, `RTD1295_RSTN_DCPHY_ALERT_RX`, `RTD1295_ISO_RSTN_IR`; `RTD1295_RSTN_USB3_PHY0_POW`, `RTD1295_RSTN_USB_PHY3`, `RTD1295_RSTN_DCPHY_PTR`, `RTD1295_ISO_RSTN_CEC0`; `RTD1295_RSTN_GSPI`, `RTD1295_RSTN_USB_PHY2`, `RTD1295_RSTN_DCPHY_LDO`, `RTD1295_ISO_RSTN_CEC1`; `RTD1295_RSTN_USB3_P0_MDIO`, `RTD1295_RSTN_USB3_PHY1_POW`, `RTD1295_RSTN_DCPHY_SSC_DIG`, `RTD1295_ISO_RSTN_DP`. Additional duplicate-value groups: 27. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
32 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
