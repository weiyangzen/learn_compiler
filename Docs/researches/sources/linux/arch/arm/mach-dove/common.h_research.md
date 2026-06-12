# Research: sources/linux/arch/arm/mach-dove/common.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-dove` sources.

## Important APIs/Data Structures
Named data structures: `mv643xx_eth_platform_data`, `mv_sata_platform_data`.
Notable constants/macros: `__ARCH_DOVE_COMMON_H`.

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `linux/reboot.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-dove` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
