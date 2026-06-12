# Research: sources/linux/include/dt-bindings/clock/bcm3368-clock.h

## Purpose
This header defines Broadcom BCM3368 clock-gate IDs for MAC, USB, SPI, Ethernet, NTP, ACP, and PHY-related clocks used in DTS clock specifiers.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 17 binding macros. Early entries include `BCM3368_CLK_MAC`, `BCM3368_CLK_TC`, `BCM3368_CLK_US_TOP`, `BCM3368_CLK_DS_TOP`, `BCM3368_CLK_ACM`, `BCM3368_CLK_SPI`, and the tail includes `BCM3368_CLK_ACP_A`, `BCM3368_CLK_EMUSB`, `BCM3368_CLK_ENET0`, `BCM3368_CLK_ENET1`, `BCM3368_CLK_USBSU`, `BCM3368_CLK_EPHY`. Main macro groups are `BCM3368_CLK`: `BCM3368_CLK_MAC`, `BCM3368_CLK_TC`, `BCM3368_CLK_US_TOP`, `BCM3368_CLK_DS_TOP`. Numeric values span at least `BCM3368_CLK_MAC` = 3 through `BCM3368_CLK_EPHY` = 21. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLOCK_BCM3368_H`. The license marker is `SPDX-License-Identifier: GPL-2.0+`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

