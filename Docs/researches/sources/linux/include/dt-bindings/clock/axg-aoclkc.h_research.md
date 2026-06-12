# Research: sources/linux/include/dt-bindings/clock/axg-aoclkc.h

## Purpose
This header defines Amlogic Meson AXG always-on clock-controller IDs. It covers AO peripheral gates and derived low-frequency clock selectors/dividers used by always-on DTS nodes.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 17 binding macros. Early entries include `CLKID_AO_REMOTE`, `CLKID_AO_I2C_MASTER`, `CLKID_AO_I2C_SLAVE`, `CLKID_AO_UART1`, `CLKID_AO_UART2`, `CLKID_AO_IR_BLASTER`, and the tail includes `CLKID_AO_CTS_OSCIN`, `CLKID_AO_32K_PRE`, `CLKID_AO_32K_DIV`, `CLKID_AO_32K_SEL`, `CLKID_AO_32K`, `CLKID_AO_CTS_RTC_OSCIN`. Main macro groups are `CLKID_AO`: `CLKID_AO_REMOTE`, `CLKID_AO_I2C_MASTER`, `CLKID_AO_I2C_SLAVE`, `CLKID_AO_UART1`. Numeric values span at least `CLKID_AO_REMOTE` = 0 through `CLKID_AO_CTS_RTC_OSCIN` = 16. The `CLKID_*` namespace is a flat clock-provider output index list; consumers pass these values in `clocks` specifiers.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `DT_BINDINGS_CLOCK_AMLOGIC_MESON_AXG_AOCLK`. The license marker is `SPDX-License-Identifier: (GPL-2.0+ OR BSD-3-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

