# Research: sources/linux/include/dt-bindings/reset/stm32mp13-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the ST STM32MP13 SoC reset provider. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 100 lines and uses the include guard `_DT_BINDINGS_STM32MP13_RESET_H_`. The first exported symbol is `TIM2_R` and the last is `RST_SCMI_MDMA`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 87 exported defines were parsed; 87 have literal numeric values spanning 0..14238 with 87 unique value(s) and 35 gap(s). The exported symbols are concentrated in these namespace/family groups: `RST_SCMI` (2), `TIM2` (1), `TIM3` (1), `TIM4` (1), `TIM5` (1), `TIM6` (1).

Key families in this file:
- `RST_SCMI`: 2 defines, values 0..1; examples `RST_SCMI_LTDC`, `RST_SCMI_MDMA`.
- `ADC1`: 1 defines, values 13957..13957; examples `ADC1_R`.
- `ADC2`: 1 defines, values 13958..13958; examples `ADC2_R`.
- `AXIMC`: 1 defines, values 14160..14160; examples `AXIMC_R`.
- `CRC1`: 1 defines, values 14228..14228; examples `CRC1_R`.
- `CRYP1`: 1 defines, values 14148..14148; examples `CRYP1_R`.
- `DCMIPP`: 1 defines, values 13761..13761; examples `DCMIPP_R`.
- `DDRPERFM`: 1 defines, values 13768..13768; examples `DDRPERFM_R`.

No duplicate literal numeric values were detected across the parsed defines. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
The numeric space has 35 gap(s), which is normal for hardware bit/register layouts but risky if renumbered casually. Large sparse IDs appear to encode register offsets or SCMI-facing indices, so consumers must not assume dense zero-based reset IDs. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
