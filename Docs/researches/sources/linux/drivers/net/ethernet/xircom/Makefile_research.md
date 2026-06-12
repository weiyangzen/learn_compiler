# Research: sources/linux/drivers/net/ethernet/xircom/Makefile

## Purpose
This Makefile connects the Xircom PCMCIA Kconfig symbol to the driver object built by Kbuild.

## Important APIs and Data Structures
- `obj-$(CONFIG_PCMCIA_XIRC2PS) += xirc2ps_cs.o` is the sole build rule.
- Kbuild interprets the `CONFIG_PCMCIA_XIRC2PS` value to decide built-in, module, or omitted build output.

## Control Flow
During kernel build, Kbuild evaluates `CONFIG_PCMCIA_XIRC2PS`. With `y`, `xirc2ps_cs.o` is linked into the built-in objects for the directory; with `m`, it becomes part of the `xirc2ps_cs` module; with `n` or unset, it is not built.

## Dependencies
This file depends on the sibling Kconfig fragment to define `CONFIG_PCMCIA_XIRC2PS` and on the presence of `xirc2ps_cs.c`. Header and subsystem dependencies are handled by Kconfig and the source file includes, not by this Makefile.

## Integration Points
The Makefile is sourced by the parent Ethernet Makefile. Its object name matches the PCMCIA driver's module name, Kconfig help text, and `pcmcia_driver.name`.

## Risks
There is little logic here, but renaming the source or Kconfig symbol without updating this rule would silently drop or break the driver build. Because there is only one object, there are no partial-link ordering issues in this directory.

## Test and Build Signals
The build signal is simple: `CONFIG_PCMCIA_XIRC2PS=m` should produce `drivers/net/ethernet/xircom/xirc2ps_cs.ko`, and `CONFIG_PCMCIA_XIRC2PS=y` should include `xirc2ps_cs.o` in the built-in link. No runtime behavior is defined in this file.
