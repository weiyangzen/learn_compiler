# Research: sources/linux/include/dt-bindings/clock/bcm-cygnus.h

## Purpose
This header defines Broadcom Cygnus PLL and peripheral clock IDs. It names GENPLL, LCPLL, MIPIPLL, ASIU, and AUDIOPLL roots plus their channel outputs. Source comments identify this as binding constants and add context such as `GENPLL clock ID`; `LCPLL0 clock ID`; `MIPI PLL clock ID`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 28 binding macros. Early entries include `BCM_CYGNUS_GENPLL`, `BCM_CYGNUS_GENPLL_AXI21_CLK`, `BCM_CYGNUS_GENPLL_250MHZ_CLK`, `BCM_CYGNUS_GENPLL_IHOST_SYS_CLK`, `BCM_CYGNUS_GENPLL_ENET_SW_CLK`, `BCM_CYGNUS_GENPLL_AUDIO_125_CLK`, and the tail includes `BCM_CYGNUS_ASIU_ADC_CLK`, `BCM_CYGNUS_ASIU_PWM_CLK`, `BCM_CYGNUS_AUDIOPLL`, `BCM_CYGNUS_AUDIOPLL_CH0`, `BCM_CYGNUS_AUDIOPLL_CH1`, `BCM_CYGNUS_AUDIOPLL_CH2`. Main macro groups are `BCM_CYGNUS`: `BCM_CYGNUS_GENPLL`, `BCM_CYGNUS_GENPLL_AXI21_CLK`, `BCM_CYGNUS_GENPLL_250MHZ_CLK`, `BCM_CYGNUS_GENPLL_IHOST_SYS_CLK`. Numeric values span at least `BCM_CYGNUS_GENPLL` = 0 through `BCM_CYGNUS_GENPLL_CAN_CLK` = 6. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_CLOCK_BCM_CYGNUS_H`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. Unused or skipped slots are intentional ABI padding; compacting them would change downstream indexes.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

