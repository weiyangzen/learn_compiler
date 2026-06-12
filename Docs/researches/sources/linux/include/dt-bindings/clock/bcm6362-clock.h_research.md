# Research: sources/linux/include/dt-bindings/clock/bcm6362-clock.h

## Purpose
This header defines Broadcom BCM6362 clock IDs for ADSL, MIPS, WLAN, packet engines, SAR, ROBOSW, PCM, USB, IPsec, SPI, PCIe, FAP, PHYMIPS, and NAND clocks.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 19 binding macros. Early entries include `BCM6362_CLK_ADSL_QPROC`, `BCM6362_CLK_ADSL_AFE`, `BCM6362_CLK_ADSL`, `BCM6362_CLK_MIPS`, `BCM6362_CLK_WLAN_OCP`, `BCM6362_CLK_SWPKT_USB`, and the tail includes `BCM6362_CLK_SPI`, `BCM6362_CLK_HSSPI`, `BCM6362_CLK_PCIE`, `BCM6362_CLK_FAP`, `BCM6362_CLK_PHYMIPS`, `BCM6362_CLK_NAND`. Main macro groups are `BCM6362_CLK`: `BCM6362_CLK_ADSL_QPROC`, `BCM6362_CLK_ADSL_AFE`, `BCM6362_CLK_ADSL`, `BCM6362_CLK_MIPS`. Numeric values span at least `BCM6362_CLK_ADSL_QPROC` = 1 through `BCM6362_CLK_NAND` = 20. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLOCK_BCM6362_H`. The license marker is `SPDX-License-Identifier: GPL-2.0+`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

