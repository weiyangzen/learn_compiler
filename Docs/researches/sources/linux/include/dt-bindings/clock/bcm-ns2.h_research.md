# Research: sources/linux/include/dt-bindings/clock/bcm-ns2.h

## Purpose
This header defines Broadcom NS2 PLL clock IDs for SCR, LCPLL DDR, and LCPLL ports domains. Channel macros cover real outputs and documented unused channel slots. Source comments identify this as binding constants and add context such as `GENPLL SCR clock channel ID`; `GENPLL SW clock channel ID`; `LCPLL DDR clock channel ID`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 28 binding macros. Early entries include `BCM_NS2_GENPLL_SCR`, `BCM_NS2_GENPLL_SCR_SCR_CLK`, `BCM_NS2_GENPLL_SCR_FS_CLK`, `BCM_NS2_GENPLL_SCR_AUDIO_CLK`, `BCM_NS2_GENPLL_SCR_CH3_UNUSED`, `BCM_NS2_GENPLL_SCR_CH4_UNUSED`, and the tail includes `BCM_NS2_LCPLL_PORTS_WAN_CLK`, `BCM_NS2_LCPLL_PORTS_RGMII_CLK`, `BCM_NS2_LCPLL_PORTS_CH2_UNUSED`, `BCM_NS2_LCPLL_PORTS_CH3_UNUSED`, `BCM_NS2_LCPLL_PORTS_CH4_UNUSED`, `BCM_NS2_LCPLL_PORTS_CH5_UNUSED`. Main macro groups are `BCM_NS2`: `BCM_NS2_GENPLL_SCR`, `BCM_NS2_GENPLL_SCR_SCR_CLK`, `BCM_NS2_GENPLL_SCR_FS_CLK`, `BCM_NS2_GENPLL_SCR_AUDIO_CLK`. Numeric values span at least `BCM_NS2_GENPLL_SCR` = 0 through `BCM_NS2_GENPLL_SCR_CH5_UNUSED` = 6. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_CLOCK_BCM_NS2_H`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. Unused or skipped slots are intentional ABI padding; compacting them would change downstream indexes.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

