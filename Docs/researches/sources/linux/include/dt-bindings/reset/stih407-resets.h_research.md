# Research: sources/linux/include/dt-bindings/reset/stih407-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the stih407-resets SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 66 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_STIH407`. The first exported symbol is `STIH407_EMISS_POWERDOWN` and the last is `STIH407_PICOPHY2_RESET`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 46 exported defines were parsed; 46 have literal numeric values spanning 0..32 with 33 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `STIH407_USB2` (4), `STIH407_ST231` (4), `STIH407_SATA1` (3), `STIH407_SATA0` (3), `STIH407_ETH1` (2), `STIH407_PCIE1` (2).

Key families in this file:
- `STIH407_ST231`: 4 defines, values 29..32; examples `STIH407_ST231_AUD_SOFTRESET`, `STIH407_ST231_DMU_SOFTRESET`, `STIH407_ST231_GP0_SOFTRESET`.
- `STIH407_USB2`: 4 defines, values 4..28; examples `STIH407_USB2_PORT1_POWERDOWN`, `STIH407_USB2_PORT0_POWERDOWN`, `STIH407_USB2_PORT0_SOFTRESET`.
- `STIH407_SATA0`: 3 defines, values 6..11; examples `STIH407_SATA0_POWERDOWN`, `STIH407_SATA0_SOFTRESET`, `STIH407_SATA0_PWR_SOFTRESET`.
- `STIH407_SATA1`: 3 defines, values 7..12; examples `STIH407_SATA1_POWERDOWN`, `STIH407_SATA1_SOFTRESET`, `STIH407_SATA1_PWR_SOFTRESET`.
- `STIH407_ETH1`: 2 defines, values 0..2; examples `STIH407_ETH1_POWERDOWN`, `STIH407_ETH1_SOFTRESET`.
- `STIH407_PCIE0`: 2 defines, values 4..7; examples `STIH407_PCIE0_POWERDOWN`, `STIH407_PCIE0_SOFTRESET`.
- `STIH407_PCIE1`: 2 defines, values 5..6; examples `STIH407_PCIE1_POWERDOWN`, `STIH407_PCIE1_SOFTRESET`.
- `STIH407_BLITTER`: 1 defines, values 14..14; examples `STIH407_BLITTER_SOFTRESET`.

Duplicate numeric groups include `STIH407_EMISS_POWERDOWN`, `STIH407_ETH1_SOFTRESET`, `STIH407_PICOPHY0_RESET`; `STIH407_NAND_POWERDOWN`, `STIH407_MMC1_SOFTRESET`, `STIH407_PICOPHY1_RESET`; `STIH407_ETH1_POWERDOWN`, `STIH407_PICOPHY_SOFTRESET`, `STIH407_PICOPHY2_RESET`; `STIH407_USB3_POWERDOWN`, `STIH407_IRB_SOFTRESET`; `STIH407_USB2_PORT1_POWERDOWN`, `STIH407_PCIE0_SOFTRESET`. Additional duplicate-value groups: 5. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
10 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
