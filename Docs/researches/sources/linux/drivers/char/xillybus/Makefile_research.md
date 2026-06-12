# Research: sources/linux/drivers/char/xillybus/Makefile

## Purpose
Maps Xillybus Kconfig symbols to the concrete object files that implement the shared class helper, the common core, the PCIe and OF frontends, and the USB variant.

## Important APIs/Data Structures
- `obj-$(CONFIG_XILLYBUS_CLASS) += xillybus_class.o`
- `obj-$(CONFIG_XILLYBUS) += xillybus_core.o`
- `obj-$(CONFIG_XILLYBUS_PCIE) += xillybus_pcie.o`
- `obj-$(CONFIG_XILLYBUS_OF) += xillybus_of.o`
- `obj-$(CONFIG_XILLYUSB) += xillyusb.o`

## Control Flow
This file has build-time rather than runtime flow. Kbuild evaluates the active config symbols and compiles only the matching source files, allowing the class helper to be shared by both the PCIe/OF implementation and the independent USB implementation.

## Dependencies
- Kconfig symbols declared in `Kconfig`.
- Source/object correspondence for each Xillybus translation unit.

## Integration Points
The file is the build graph for the entire Xillybus subset. It is where the architectural decomposition becomes explicit: `xillybus_core.o` is only built with `CONFIG_XILLYBUS`, while `xillyusb.o` stands alone but still relies on `xillybus_class.o`.

## Risks
Incorrect symbol-to-object wiring would either omit required components or build unsupported ones. Because the core and transports are split, removing `xillybus_class.o` from one path would break dynamic device-node creation even if transport probing still built.

## Test/Build Signals
The main signal is clean Kbuild resolution for each configuration combination. Link-time unresolved symbols between the transport files, core, and class helper would surface immediately here.
