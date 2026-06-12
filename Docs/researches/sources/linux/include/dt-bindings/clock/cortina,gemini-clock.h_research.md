# Research: sources/linux/include/dt-bindings/clock/cortina,gemini-clock.h

## Purpose
This header defines Cortina Gemini clock IDs for base clocks and gate clocks. It exposes RTC/AHB/APB/CPU/PCI/TVC/UART clocks and gate IDs for peripherals such as USB, IDE, PCI, DDR, flash, and boot. Source comments identify this as binding constants and add context such as `RTC, AHB, APB, CPU, PCI, TVC, UART clocks and 13 gates`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 22 binding macros. Early entries include `GEMINI_NUM_CLKS`, `GEMINI_CLK_RTC`, `GEMINI_CLK_AHB`, `GEMINI_CLK_APB`, `GEMINI_CLK_CPU`, `GEMINI_CLK_PCI`, and the tail includes `GEMINI_CLK_GATE_IDE`, `GEMINI_CLK_GATE_PCI`, `GEMINI_CLK_GATE_DDR`, `GEMINI_CLK_GATE_FLASH`, `GEMINI_CLK_GATE_TVC`, `GEMINI_CLK_GATE_BOOT`. Main macro groups are `GEMINI_CLK`: `GEMINI_CLK_RTC`, `GEMINI_CLK_AHB`, `GEMINI_CLK_APB`, `GEMINI_CLK_CPU`; `GEMINI_NUM`: `GEMINI_NUM_CLKS`. Numeric values span at least `GEMINI_CLK_RTC` = 0 through `GEMINI_NUM_CLKS` = 20.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `DT_BINDINGS_CORTINA_GEMINI_CLOCK_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Count or maximum macros are integration aids for provider array sizing and validation.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. Provider tests should compare descriptor-array length against the count or max macro.

