# Research: sources/linux/include/dt-bindings/clock/bcm63268-clock.h

## Purpose
This header defines Broadcom BCM63268 clock IDs covering VDSL, MIPS, WLAN, DECT, FAP, NAND, SAR, PCM, USB, and timed/reference clock outputs.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 35 binding macros. Early entries include `BCM63268_CLK_DIS_GLESS`, `BCM63268_CLK_VDSL_QPROC`, `BCM63268_CLK_VDSL_AFE`, `BCM63268_CLK_VDSL`, `BCM63268_CLK_MIPS`, `BCM63268_CLK_WLAN_OCP`, and the tail includes `BCM63268_TCLK_WAKEON_DSL`, `BCM63268_TCLK_FAP1`, `BCM63268_TCLK_FAP2`, `BCM63268_TCLK_UTO_50`, `BCM63268_TCLK_UTO_EXTIN`, `BCM63268_TCLK_USB_REF`. Main macro groups are `BCM63268_CLK`: `BCM63268_CLK_DIS_GLESS`, `BCM63268_CLK_VDSL_QPROC`, `BCM63268_CLK_VDSL_AFE`, `BCM63268_CLK_VDSL`; `BCM63268_TCLK`: `BCM63268_TCLK_EPHY1`, `BCM63268_TCLK_EPHY2`, `BCM63268_TCLK_EPHY3`, `BCM63268_TCLK_GPHY1`. Numeric values span at least `BCM63268_CLK_DIS_GLESS` = 0 through `BCM63268_CLK_ROBOSW250` = 31. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLOCK_BCM63268_H`. The license marker is `SPDX-License-Identifier: GPL-2.0+`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

