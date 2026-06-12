# Research: sources/linux/include/dt-bindings/reset/realtek,rtd1195.h

## Purpose
This header defines devicetree-visible reset IDs for the realtek,rtd1195 SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 74 lines and uses the include guard `DT_BINDINGS_RESET_RTD1195_H`. The first exported symbol is `RTD1195_RSTN_MISC` and the last is `RTD1195_ISO_RSTN_CBUS`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 56 exported defines were parsed; 56 have literal numeric values spanning 0..30 with 31 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `RTD1195_RSTN` (42), `RTD1195_ISO` (14).

Key families in this file:
- `RTD1195_RSTN`: 42 defines, values 0..30; examples `RTD1195_RSTN_MISC`, `RTD1195_RSTN_RNG`, `RTD1195_RSTN_USB3_POW`.
- `RTD1195_ISO`: 14 defines, values 0..13; examples `RTD1195_ISO_RSTN_VFD`, `RTD1195_ISO_RSTN_IR`, `RTD1195_ISO_RSTN_CEC0`.

Duplicate numeric groups include `RTD1195_RSTN_MISC`, `RTD1195_RSTN_ACPU`, `RTD1195_RSTN_SB2`, `RTD1195_ISO_RSTN_VFD`; `RTD1195_RSTN_RNG`, `RTD1195_RSTN_VCPU`, `RTD1195_ISO_RSTN_IR`; `RTD1195_RSTN_USB3_POW`, `RTD1195_ISO_RSTN_CEC0`; `RTD1195_RSTN_GSPI`, `RTD1195_ISO_RSTN_CEC1`; `RTD1195_RSTN_USB3_P0_MDIO`, `RTD1195_ISO_RSTN_DP`. Additional duplicate-value groups: 14. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
19 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
