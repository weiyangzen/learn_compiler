# Research: sources/linux/include/dt-bindings/clock/bcm6368-clock.h

## Purpose
This header defines Broadcom BCM6368 clock IDs for VDSL, PHYMIPS, packet engines, SAR, ROBOSW, UTOPIA, PCM, USB, NAND, and IPsec clocks.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 17 binding macros. Early entries include `BCM6368_CLK_VDSL_QPROC`, `BCM6368_CLK_VDSL_AFE`, `BCM6368_CLK_VDSL_BONDING`, `BCM6368_CLK_VDSL`, `BCM6368_CLK_PHYMIPS`, `BCM6368_CLK_SWPKT_USB`, and the tail includes `BCM6368_CLK_UTOPIA`, `BCM6368_CLK_PCM`, `BCM6368_CLK_USBH`, `BCM6368_CLK_DIS_GLESS`, `BCM6368_CLK_NAND`, `BCM6368_CLK_IPSEC`. Main macro groups are `BCM6368_CLK`: `BCM6368_CLK_VDSL_QPROC`, `BCM6368_CLK_VDSL_AFE`, `BCM6368_CLK_VDSL_BONDING`, `BCM6368_CLK_VDSL`. Numeric values span at least `BCM6368_CLK_VDSL_QPROC` = 2 through `BCM6368_CLK_IPSEC` = 18. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLOCK_BCM6368_H`. The license marker is `SPDX-License-Identifier: GPL-2.0+`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

