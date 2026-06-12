# Research: sources/linux/drivers/misc/c2port/Kconfig

## Purpose
Defines Kconfig options for Silicon Labs C2 port support and the Eurotech Duramar 2150 board-specific C2 adapter.

## Important APIs/Data Structures
The main option is `C2PORT`, a tristate menuconfig for the generic C2 core. The child option is `C2PORT_DURAMAR_2150`, a tristate client driver that depends on `X86`.

## Control Flow
There is no runtime control flow. Selection of `C2PORT` exposes the child menu, builds the generic C2 class/sysfs core, and allows board-specific client modules to register C2 devices. Selection of `C2PORT_DURAMAR_2150` enables the Duramar 2150 I/O-port implementation.

## Dependencies
`C2PORT_DURAMAR_2150` depends on x86 because the implementation uses fixed legacy I/O ports and `inb`/`outb`. The core option itself has no explicit dependency in this file.

## Integration Points
The options are consumed by `sources/linux/drivers/misc/c2port/Makefile`. The help text documents module names: `c2port_core` for the core and `c2port-duramar2150` for the board client.

## Risks
The Kconfig help warns that the core alone is not enough; a client module is usually needed. Enabling the Duramar client on unsupported hardware would expose fixed I/O port access if built and loaded, though Kconfig limits it to x86.

## Test/Build Signals
Configuration tests are whether `CONFIG_C2PORT` builds `core.o` and whether `CONFIG_C2PORT_DURAMAR_2150` builds `c2port-duramar2150.o`. Runtime validation is outside Kconfig and appears through `/sys/class/c2port` devices registered by clients.
