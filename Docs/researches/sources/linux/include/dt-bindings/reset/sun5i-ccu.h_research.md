# Research: sources/linux/include/dt-bindings/reset/sun5i-ccu.h

## Purpose
This header defines devicetree-visible reset IDs for the Allwinner sun5i clock control unit reset controller. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 23 lines and uses the include guard `_RST_SUN5I_H_`. The first exported symbol is `RST_USB_PHY0` and the last is `RST_IEP`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 11 exported defines were parsed; 11 have literal numeric values spanning 0..10 with 11 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `RST_USB` (2), `RST_DE` (2), `RST_GPS` (1), `RST_TVE` (1), `RST_LCD` (1), `RST_CSI` (1).

Key families in this file:
- `RST_DE`: 2 defines, values 3..4; examples `RST_DE_BE`, `RST_DE_FE`.
- `RST_USB`: 2 defines, values 0..1; examples `RST_USB_PHY0`, `RST_USB_PHY1`.
- `RST_CSI`: 1 defines, values 7..7; examples `RST_CSI`.
- `RST_GPS`: 1 defines, values 2..2; examples `RST_GPS`.
- `RST_GPU`: 1 defines, values 9..9; examples `RST_GPU`.
- `RST_IEP`: 1 defines, values 10..10; examples `RST_IEP`.
- `RST_LCD`: 1 defines, values 6..6; examples `RST_LCD`.
- `RST_TVE`: 1 defines, values 5..5; examples `RST_TVE`.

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
