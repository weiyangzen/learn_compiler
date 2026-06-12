# Research: sources/linux/arch/m68k/coldfire/Makefile

## Purpose
This Makefile is the build map for ColdFire-specific m68k support. It selects common core objects, SoC-family BSP files, optional timer implementations, and board-level registration code according to Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_COLDFIRE) += cache.o clk.o device.o entry.o vectors.o`: common ColdFire core.
- `obj-$(CONFIG_M52xx/53xx/54xx/...) += ...`: per-SoC BSP and interrupt-controller selections.
- `obj-$(CONFIG_COLDFIRE_PIT_TIMER)`, `obj-$(CONFIG_COLDFIRE_TIMERS)`, `obj-$(CONFIG_COLDFIRE_SLTIMERS)`: mutually different timer back ends.
- `obj-$(CONFIG_NETtel)`, `obj-$(CONFIG_FIREBEE)`, `obj-$(CONFIG_AMCORE)`, `obj-$(CONFIG_STMARK2)`: board-specific extras.
- `asflags-$(CONFIG_FULLDEBUG) := -DDEBUGGER_COMPATIBLE_CACHE=1`: assembly build flag for debug-compatible cache handling.

## Control Flow
Build-time control flow is configuration-driven. Kbuild always links the common ColdFire core when `CONFIG_COLDFIRE` is set, then appends the SoC-specific BSP objects matching the selected CPU family, then optionally adds timer, PCI, and board-support objects.

## Dependencies
The file depends entirely on Kconfig symbols and Kbuild semantics. Its object choices reveal architectural dependencies such as which interrupt-controller implementation pairs with each CPU family and which timer implementation a given kernel configuration must provide.

## Integration Points
This Makefile is the integration boundary between generic m68k build logic and the ColdFire subarchitecture. Adding a new CPU family or board requires both a source file and a new `obj-*` entry here.

## Risks
Incorrect object selection can create subtle link-time or runtime failures, especially because timer, reset, and interrupt-controller files are family-specific. The debug cache flag also changes assembly behavior globally for this directory, so configuration mismatches can affect low-level startup or trap handling.

## Test/Build Signals
- Build success is strongly configuration-sensitive; each `CONFIG_M*` family should pull the expected BSP, INTC, and reset objects.
- There are no tests in the file itself; validation is seeing the intended object set compiled and linked for a given ColdFire defconfig.
- Runtime validation depends on the selected low-level objects: startup, IRQ delivery, timers, and board devices all depend on this wiring.
