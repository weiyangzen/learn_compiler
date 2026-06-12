# Research: sources/linux/arch/arm/mach-footbridge/include/mach/irqs.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach` sources.

## Important APIs/Data Structures
Notable constants/macros: `NR_IRQS`, `NR_DC21285_IRQS`, `_ISA_IRQ`, `_ISA_INR`, `_DC21285_IRQ`, `_DC21285_INR`, `IRQ_CONRX`, `IRQ_CONTX`, `IRQ_TIMER1`, `IRQ_TIMER2`, `IRQ_TIMER3`, `IRQ_IN0`, and 58 more..

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `asm/mach-types.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
