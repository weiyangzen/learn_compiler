# Research: sources/linux/include/dt-bindings/clock/bcm2835-aux.h

## Purpose
This header defines the BCM2835 auxiliary clock IDs for mini-UART and auxiliary SPI controllers. The count macro defines the size of the auxiliary clock-provider output table.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 4 binding macros. Early entries include `BCM2835_AUX_CLOCK_UART`, `BCM2835_AUX_CLOCK_SPI1`, `BCM2835_AUX_CLOCK_SPI2`, `BCM2835_AUX_CLOCK_COUNT`. Main macro groups are `BCM2835_AUX`: `BCM2835_AUX_CLOCK_UART`, `BCM2835_AUX_CLOCK_SPI1`, `BCM2835_AUX_CLOCK_SPI2`, `BCM2835_AUX_CLOCK_COUNT`. Numeric values span at least `BCM2835_AUX_CLOCK_UART` = 0 through `BCM2835_AUX_CLOCK_COUNT` = 3. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. This file has no conventional include guard, so repeated inclusion relies on the constants being identical definitions. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Count or maximum macros are integration aids for provider array sizing and validation.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The absence of an include guard increases the cost of accidental duplicate or conflicting definitions if this file is included through multiple paths.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. Provider tests should compare descriptor-array length against the count or max macro.

