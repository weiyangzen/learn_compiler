# Research: sources/linux/drivers/video/console/Makefile

## Purpose
This Makefile maps console Kconfig symbols to object files for the low-level video console drivers.

## Important APIs and Data Structures
The file uses standard kernel `obj-$(CONFIG_...)` assignments. The mappings are `dummycon.o`, `newport_con.o`, `sticon.o`, `vgacon.o`, and `mdacon.o`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_SYMBOL)` expression. Built-in `y` symbols add objects to built-in compilation; module `m` symbols build modules where the corresponding Kconfig allows tristate.

## Dependencies
It depends on the Kconfig symbols defined in the adjacent `Kconfig`: `CONFIG_DUMMY_CONSOLE`, `CONFIG_SGI_NEWPORT_CONSOLE`, `CONFIG_STI_CONSOLE`, `CONFIG_VGA_CONSOLE`, and `CONFIG_MDA_CONSOLE`.

## Integration Points
This file is the build bridge from configuration to the C implementations in the same directory. It relies on the parent video Makefile to descend into `drivers/video/console`.

## Risks
Incorrect object mapping would cause a selected console to be unavailable at link/load time. Because several consoles interact with VT takeover, missing or extra objects can change boot console ownership. There is no ordering logic here; any required ordering must come from initcall behavior inside the C files.

## Test and Build Signals
Build signals are straightforward: enabling each config symbol should compile the corresponding object, and disabling it should omit the object. Module-capable options such as MDA and Newport should produce modules when selected as `m`.
