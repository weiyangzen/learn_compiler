# Research: sources/linux/include/dt-bindings/reset/qcom,gcc-msm8660.h

## Purpose
This header defines devicetree-visible reset IDs for the Qualcomm gcc-msm8660 global clock/reset controller (GCC). It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 126 lines and uses the include guard `_DT_BINDINGS_RESET_MSM_GCC_8660_H`. The first exported symbol is `AFAB_CORE_RESET` and the last is `PRNG_RESET`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 116 exported defines were parsed; 116 have literal numeric values spanning 0..115 with 116 unique value(s) and 0 gap(s). The exported symbols are concentrated in these namespace/family groups: `SFAB` (18), `USB` (9), `AFAB` (7), `SCSS` (6), `ADM1` (6), `DFAB` (6).

Key families in this file:
- `SFAB`: 18 defines, values 7..112; examples `SFAB_CORE_RESET`, `SFAB_ADM0_M0_RESET`, `SFAB_ADM0_M1_RESET`.
- `USB`: 9 defines, values 68..114; examples `USB_HS1_RESET`, `USB_HS2_XCVR_RESET`, `USB_HS2_RESET`.
- `AFAB`: 7 defines, values 0..30; examples `AFAB_CORE_RESET`, `AFAB_SMPSS_S_RESET`, `AFAB_SMPSS_M1_RESET`.
- `ADM1`: 6 defines, values 20..25; examples `ADM1_C3_RESET`, `ADM1_C2_RESET`, `ADM1_C1_RESET`.
- `DFAB`: 6 defines, values 31..37; examples `DFAB_CORE_RESET`, `DFAB_SFAB_M_RESET`, `DFAB_SWAY0_RESET`.
- `SCSS`: 6 defines, values 1..108; examples `SCSS_SYS_RESET`, `SCSS_SYS_POR_RESET`, `SCSS_CORE0_RESET`.
- `ADM0`: 5 defines, values 11..15; examples `ADM0_C2_RESET`, `ADM0_C1_RESET`, `ADM0_C0_RESET`.
- `MSS`: 3 defines, values 100..102; examples `MSS_SLP_RESET`, `MSS_MARM_SAW_RESET`, `MSS_WDOG_RESET`.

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
