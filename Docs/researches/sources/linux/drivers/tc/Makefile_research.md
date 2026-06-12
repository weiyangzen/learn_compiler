# Research: sources/linux/drivers/tc/Makefile

## Purpose
This Makefile connects the TURBOchannel bus support sources to the kernel build. It builds both bus enumeration (`tc.o`) and driver-core glue (`tc-driver.o`) when `CONFIG_TC` is enabled.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_TC) += tc.o tc-driver.o`. There are no C APIs or data structures in this file.

## Control flow
Kbuild evaluates `CONFIG_TC`; if set to built-in or module-capable form as appropriate for this tree, it includes both object files in the drivers/tc build. The order places `tc.o` before `tc-driver.o`, but both are part of the same subsystem selection.

## Dependencies
This file depends on a Kconfig symbol named `CONFIG_TC` being defined elsewhere. The listed object files correspond to `tc.c` and `tc-driver.c`.

## Integration points
It integrates the TURBOchannel bus discovery code and bus type registration code into the kernel build, making symbols such as `tc_bus_type`, `tc_register_driver()`, and `tc_unregister_driver()` available when the subsystem is enabled.

## Risks
If either source file is omitted, the subsystem is incomplete: devices may be discovered without a bus type or drivers may not bind. There are no conditional subdirectories or module-specific split rules, so all TC support is controlled by the single `CONFIG_TC` switch.

## Test/build signals
The signal is a successful build with `CONFIG_TC` enabled that produces both `tc.o` and `tc-driver.o`. Link-time failures for `tc_bus_type` or TC registration helpers would point back to this object list or configuration.
