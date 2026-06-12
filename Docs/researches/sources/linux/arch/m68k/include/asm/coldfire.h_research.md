# Research: sources/linux/arch/m68k/include/asm/coldfire.h

## Purpose
This header collects a small set of ColdFire CPU configuration constants that other ColdFire-specific code expects, especially clock frequency and peripheral base-address configuration.

## Important APIs/Data Structures
The meaningful outputs are `MCF_CLK`, `MCF_MBAR`, and `MCF_IPSBAR`, all derived from Kconfig. There are no functions or structures.

## Control Flow
The only logic is preprocessor selection. If `CONFIG_CLOCK_FREQ` is absent, preprocessing fails with `#error`. Optional `CONFIG_MBAR` and `CONFIG_IPSBAR` gate whether the corresponding base-address macros are defined.

## Dependencies
It depends entirely on ColdFire Kconfig symbols and on board code that programs or uses the selected base addresses.

## Integration Points
Clock, timer, UART, interrupt, and peripheral drivers for ColdFire machines include this file to learn the configured core clock and internal peripheral base.

## Risks
A bad `CONFIG_CLOCK_FREQ` or base-address setting will misconfigure large portions of the system. The file deliberately pushes correctness into configuration rather than hard-coded enumeration.

## Test/Build Signals
Build-time failure on missing `CONFIG_CLOCK_FREQ` is an explicit signal. Runtime signals include correct peripheral register access and timing-sensitive behavior on ColdFire targets.
