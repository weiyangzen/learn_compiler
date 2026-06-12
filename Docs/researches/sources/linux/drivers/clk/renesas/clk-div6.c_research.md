# Research: sources/linux/drivers/clk/renesas/clk-div6.c

## Purpose
This file implements the generic Renesas CPG DIV6 clock type: a 6-bit programmable divider clock with optional parent selection and resume-time state restoration support.

## Important APIs/Data Structures
- `struct div6_clock` stores the mapped register, current divisor, optional parent mapping, and a PM notifier.
- `cpg_div6_clock_ops` implements enable/disable, parent selection, rate determination, and rate programming.
- `cpg_div6_register()` is the exported constructor used by other Renesas clock code.
- `cpg_div6_clock_init()` is the DT-driven early provider hook via `CLK_OF_DECLARE`.

## Control Flow
For DT-created clocks, `cpg_div6_clock_init()` maps the register block, reads parent names and clock names from DT, registers a DIV6 clock via `cpg_div6_register()`, and publishes a simple clock provider. During runtime, CCF callbacks manipulate the divider register, and the PM notifier re-applies stopped/running state on resume.

## Dependencies
The file depends on the common clock framework, OF helpers, notifier/PM APIs, and the exported declaration in `clk-div6.h`.

## Integration Points
Other Renesas clock drivers call `cpg_div6_register()` directly, and DT nodes compatible with `renesas,cpg-div6-clock` use the early `CLK_OF_DECLARE` path.

## Risks
The resume notifier explicitly notes incomplete support for multi-parent restore, so parented DIV6 clocks are a known edge case. Register semantics also require a non-zero divider when stopping, which is easy to mishandle in refactors.

## Test/Build Signals
Build signals are successful export and use of `cpg_div6_register()`. Runtime signals include correct divider math, stable parent switching, and reliable suspend/resume behavior on SoCs that use DIV6 clocks.
