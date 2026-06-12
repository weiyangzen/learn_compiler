# Research: sources/linux/include/dt-bindings/reset/st,stm32mp25-rcc.h

## Purpose
This header defines devicetree-visible reset IDs for the ST STM32MP25 reset and clock control block. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 167 lines and uses the include guard `_DT_BINDINGS_STM32MP25_RESET_H_`. The first exported symbol is `TIM1_R` and the last is `RST_SCMI_OSPI2DLL`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 154 exported defines were parsed; 154 have literal numeric values spanning 0..144 with 145 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `RST_SCMI` (9), `C2` (2), `C1` (2), `TIM1` (1), `TIM2` (1), `TIM3` (1).

Key families in this file:
- `RST_SCMI`: 9 defines, values 0..8; examples `RST_SCMI_C1_R`, `RST_SCMI_C2_R`, `RST_SCMI_C1_HOLDBOOT_R`.
- `C1`: 2 defines, values 130..131; examples `C1_HOLDBOOT_R`, `C1_R`.
- `C2`: 2 defines, values 129..134; examples `C2_HOLDBOOT_R`, `C2_R`.
- `ADC12`: 1 defines, values 58..58; examples `ADC12_R`.
- `ADC3`: 1 defines, values 59..59; examples `ADC3_R`.
- `C1MS`: 1 defines, values 138..138; examples `C1MS_R`.
- `C1P1`: 1 defines, values 133..133; examples `C1P1_R`.
- `C1P1POR`: 1 defines, values 132..132; examples `C1P1POR_R`.

Duplicate numeric groups include `TIM1_R`, `RST_SCMI_C1_R`; `TIM2_R`, `RST_SCMI_C2_R`; `TIM3_R`, `RST_SCMI_C1_HOLDBOOT_R`; `TIM4_R`, `RST_SCMI_C2_HOLDBOOT_R`; `TIM5_R`, `RST_SCMI_FMC`. Additional duplicate-value groups: 4. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
9 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
