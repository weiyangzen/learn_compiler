# Research: sources/linux/include/dt-bindings/clock/bcm281xx.h

## Purpose
This header defines Broadcom BCM281xx CCU compatibility strings and clock IDs. It partitions the clock namespace across ROOT, AON, HUB, MASTER, and SLAVE CCUs with terminal count macros for each provider. Source comments identify this as binding constants and add context such as `This file defines the values used to specify clocks provided by`; `the clock control units (CCUs) on Broadcom BCM281XX family SoCs.`; `These are the bcm281xx CCU device tree "compatible" strings.`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 32 binding macros. Early entries include `BCM281XX_DT_ROOT_CCU_COMPAT`, `BCM281XX_DT_AON_CCU_COMPAT`, `BCM281XX_DT_HUB_CCU_COMPAT`, `BCM281XX_DT_MASTER_CCU_COMPAT`, `BCM281XX_DT_SLAVE_CCU_COMPAT`, `BCM281XX_ROOT_CCU_FRAC_1M`, and the tail includes `BCM281XX_SLAVE_CCU_SSP2`, `BCM281XX_SLAVE_CCU_BSC1`, `BCM281XX_SLAVE_CCU_BSC2`, `BCM281XX_SLAVE_CCU_BSC3`, `BCM281XX_SLAVE_CCU_PWM`, `BCM281XX_SLAVE_CCU_CLOCK_COUNT`. Main macro groups are `BCM281XX_SLAVE`: `BCM281XX_SLAVE_CCU_UARTB`, `BCM281XX_SLAVE_CCU_UARTB2`, `BCM281XX_SLAVE_CCU_UARTB3`, `BCM281XX_SLAVE_CCU_UARTB4`; `BCM281XX_MASTER`: `BCM281XX_MASTER_CCU_SDIO1`, `BCM281XX_MASTER_CCU_SDIO2`, `BCM281XX_MASTER_CCU_SDIO3`, `BCM281XX_MASTER_CCU_SDIO4`; `BCM281XX_DT`: `BCM281XX_DT_ROOT_CCU_COMPAT`, `BCM281XX_DT_AON_CCU_COMPAT`, `BCM281XX_DT_HUB_CCU_COMPAT`, `BCM281XX_DT_MASTER_CCU_COMPAT`; `BCM281XX_AON`: `BCM281XX_AON_CCU_HUB_TIMER`, `BCM281XX_AON_CCU_PMU_BSC`, `BCM281XX_AON_CCU_PMU_BSC_VAR`, `BCM281XX_AON_CCU_CLOCK_COUNT`; `BCM281XX_ROOT`: `BCM281XX_ROOT_CCU_FRAC_1M`, `BCM281XX_ROOT_CCU_CLOCK_COUNT`. Numeric values span at least `BCM281XX_ROOT_CCU_FRAC_1M` = 0 through `BCM281XX_SLAVE_CCU_CLOCK_COUNT` = 10. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_CLOCK_BCM281XX_H`. The license marker is `SPDX-License-Identifier: GPL-2.0-only`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Count or maximum macros are integration aids for provider array sizing and validation.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. Provider tests should compare descriptor-array length against the count or max macro.

