# Research: sources/linux/include/dt-bindings/reset/nvidia,tegra114-car.h

## Purpose
This header defines devicetree-visible reset IDs for the NVIDIA Tegra 114-car SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 13 lines and uses the include guard `_DT_BINDINGS_RESET_NVIDIA_TEGRA114_CAR_H`. The first exported symbol is `TEGRA114_RST_DFLL_DVCO` and the last is `TEGRA114_RST_DFLL_DVCO`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 1 exported define(s) use expressions rather than plain numeric literals. The exported symbols are concentrated in these namespace/family groups: `TEGRA114_RST` (1).

Key families in this file:
- `TEGRA114_RST`: 1 defines, values non-literal expressions; examples `TEGRA114_RST_DFLL_DVCO`.

No duplicate literal numeric values were detected across the parsed defines. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. The reset ID is built through the local helper macro `TEGRA114_RESET(x)`, which packs the DFLL DVCO reset into bank `5 * 32 + x`; that helper is part of the binding contract even though it is not a standalone reset selector. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
The main risk is macro dependency drift: consumers need the expression macro used here to preserve the intended packed ID encoding.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
