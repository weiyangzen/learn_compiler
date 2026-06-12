# Research: sources/linux/include/dt-bindings/clock/bcm6318-clock.h

## Purpose
This header defines Broadcom BCM6318 clock IDs, including main gate clocks and UBUS/UCLK-style clocks for MIPS, PCIe, USB, SDR, SAR, and switch domains.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 34 binding macros. Early entries include `BCM6318_CLK_ADSL_ASB`, `BCM6318_CLK_USB_ASB`, `BCM6318_CLK_MIPS_ASB`, `BCM6318_CLK_PCIE_ASB`, `BCM6318_CLK_PHYMIPS_ASB`, `BCM6318_CLK_ROBOSW_ASB`, and the tail includes `BCM6318_UCLK_PERIPH`, `BCM6318_UCLK_PHYMIPS`, `BCM6318_UCLK_ROBOSW`, `BCM6318_UCLK_SAR`, `BCM6318_UCLK_SDR`, `BCM6318_UCLK_USB`. Main macro groups are `BCM6318_CLK`: `BCM6318_CLK_ADSL_ASB`, `BCM6318_CLK_USB_ASB`, `BCM6318_CLK_MIPS_ASB`, `BCM6318_CLK_PCIE_ASB`; `BCM6318_UCLK`: `BCM6318_UCLK_ADSL`, `BCM6318_UCLK_ARB`, `BCM6318_UCLK_MIPS`, `BCM6318_UCLK_PCIE`. Numeric values span at least `BCM6318_CLK_ADSL_ASB` = 0 through `BCM6318_CLK_QPROC` = 30. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLOCK_BCM6318_H`. The license marker is `SPDX-License-Identifier: GPL-2.0+`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

