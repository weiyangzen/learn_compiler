# Research: sources/linux/include/dt-bindings/reset/sun50i-h6-ccu.h

## Purpose
This header defines devicetree-visible reset IDs for the Allwinner sun50i-h6 clock control unit reset controller. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 73 lines and uses the include guard `_DT_BINDINGS_RESET_SUN50I_H6_H_`. The first exported symbol is `RST_MBUS` and the last is `RST_BUS_HDCP`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 63 exported defines were parsed; 63 have literal numeric values spanning 0..62 with 63 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `RST_BUS` (57), `RST_USB` (4), `RST_MBUS` (1), `RST_PCIE` (1).

Key families in this file:
- `RST_BUS`: 57 defines, values 1..62; examples `RST_BUS_DE`, `RST_BUS_DEINTERLACE`, `RST_BUS_GPU`.
- `RST_USB`: 4 defines, values 44..47; examples `RST_USB_PHY0`, `RST_USB_PHY1`, `RST_USB_PHY3`.
- `RST_MBUS`: 1 defines, values 0..0; examples `RST_MBUS`.
- `RST_PCIE`: 1 defines, values 55..55; examples `RST_PCIE_POWERUP`.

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
