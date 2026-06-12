# Research: sources/linux/include/dt-bindings/reset/snps,hsdk-reset.h

## Purpose
This header defines devicetree-visible reset IDs for the snps,hsdk-reset SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 17 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_SNPS_HSDK`. The first exported symbol is `HSDK_APB_RESET` and the last is `HSDK_EBI_RESET`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 9 exported defines were parsed; 9 have literal numeric values spanning 0..8 with 9 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `HSDK_APB` (1), `HSDK_AXI` (1), `HSDK_ETH` (1), `HSDK_USB` (1), `HSDK_SDIO` (1), `HSDK_HDMI` (1).

Key families in this file:
- `HSDK_APB`: 1 defines, values 0..0; examples `HSDK_APB_RESET`.
- `HSDK_AXI`: 1 defines, values 1..1; examples `HSDK_AXI_RESET`.
- `HSDK_DMAC`: 1 defines, values 7..7; examples `HSDK_DMAC_RESET`.
- `HSDK_EBI`: 1 defines, values 8..8; examples `HSDK_EBI_RESET`.
- `HSDK_ETH`: 1 defines, values 2..2; examples `HSDK_ETH_RESET`.
- `HSDK_GFX`: 1 defines, values 6..6; examples `HSDK_GFX_RESET`.
- `HSDK_HDMI`: 1 defines, values 5..5; examples `HSDK_HDMI_RESET`.
- `HSDK_SDIO`: 1 defines, values 4..4; examples `HSDK_SDIO_RESET`.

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
