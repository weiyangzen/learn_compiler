# Research: sources/linux/drivers/misc/c2port/Makefile

## Purpose
Connects the C2 port Kconfig symbols to the object files built by Kbuild.

## Important APIs/Data Structures
The key build mappings are `obj-$(CONFIG_C2PORT) += core.o` and `obj-$(CONFIG_C2PORT_DURAMAR_2150) += c2port-duramar2150.o`.

## Control Flow
There is no runtime control flow. During kernel build, Kbuild includes `core.o` when generic C2 support is enabled and includes the Duramar board adapter when its option is enabled.

## Dependencies
Depends on the Kconfig symbols defined in the sibling `Kconfig`. The Duramar object depends at source level on the exported registration API from the core, but this Makefile does not enforce ordering beyond normal Kbuild symbol selection.

## Integration Points
The generated objects become either built-in code or loadable modules according to the tristate values. The core exports `c2port_device_register`/`c2port_device_unregister`, which client objects such as `c2port-duramar2150.o` consume.

## Risks
If a client is built without the core symbol available, linking/loading would fail; the Kconfig nesting normally prevents that. There are no composite object lists or special flags, so any new client needs a new `obj-*` line.

## Test/Build Signals
Expected build artifacts are `core.o`/`c2port_core.ko` and `c2port-duramar2150.o`/module when selected. A simple build check is enabling `CONFIG_C2PORT=m` and the Duramar client as `m`.
