# Research: sources/linux/drivers/pcmcia/Makefile

## Purpose
This Makefile maps PCMCIA/PCCard Kconfig symbols to kernel objects. It defines the composition of the core PCCard module, the 16-bit PCMCIA service module, the resource-manager module, and the socket controller drivers.

## Important APIs/data structures
- `pcmcia_core-y` is built from `cs.o` and `socket_sysfs.o`; `cardbus.o` is added when `CONFIG_CARDBUS` is enabled.
- `pcmcia-y` is built from `ds.o`, `pcmcia_resource.o`, `cistpl.o`, and `pcmcia_cis.o`.
- `pcmcia_rsrc-y` is built from `rsrc_mgr.o`, with `rsrc_nonstatic.o` added for `CONFIG_PCCARD_NONSTATIC`.
- `obj-$(CONFIG_...)` lines map socket drivers and helpers to modules or built-ins.

## Control flow
The file first defines core objects, then resource-manager objects, then socket-driver objects. Compound modules such as `sa1111_cs`, `sa1100_cs`, and PXA2xx support append board-specific object files based on additional symbols. The build system interprets each `obj-$(CONFIG_SYMBOL)` as built-in, module, or absent depending on the final Kconfig value.

## Dependencies
The Makefile depends directly on the Kconfig symbols defined in `drivers/pcmcia/Kconfig` and related architecture symbols. It also depends on object files in the same directory that provide the core, resource, and socket-driver implementations.

## Integration points
This file is the build bridge between the PCMCIA Kconfig surface and the Linux kbuild system. It decides that `cardbus.c` belongs to `pcmcia_core`, while `cistpl.c`, `ds.c`, `pcmcia_cis.c`, and `pcmcia_resource.c` belong to the separate `pcmcia` module.

## Risks
Object grouping affects module load order and symbol availability. For example, CardBus support is compiled into `pcmcia_core`, while 16-bit device services are in `pcmcia`; socket registration can request-load the `pcmcia` module but CardBus operation remains available through the core when configured. Missing an object in a compound module would present as unresolved symbols or absent platform support.

## Test/build signals
Build signals are the produced objects and modules: `pcmcia_core.o`, `pcmcia.o`, `pcmcia_rsrc.o`, `yenta_socket.o`, and selected platform modules. `CONFIG_CARDBUS` should add `cardbus.o` to `pcmcia_core`, and `CONFIG_PCCARD_NONSTATIC` should add `rsrc_nonstatic.o` to `pcmcia_rsrc`.
