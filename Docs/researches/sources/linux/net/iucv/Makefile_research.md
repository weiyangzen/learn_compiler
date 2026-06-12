# Research: sources/linux/net/iucv/Makefile

## Purpose
Builds the IUCV networking objects according to Kconfig selections.

## Important APIs/Data Structures
- `obj-$(CONFIG_IUCV) += iucv.o` includes the low-level IUCV driver.
- `obj-$(CONFIG_AFIUCV) += af_iucv.o` includes the AF_IUCV socket protocol.

## Control Flow
There is no runtime control flow. Kbuild expands `obj-*` based on configuration and either links objects built-in or as modules.

## Dependencies
Depends on Kconfig symbols from `sources/linux/net/iucv/Kconfig`. The object split mirrors the source split between base IUCV infrastructure and socket protocol support.

## Integration Points
Connects the Kconfig menu to the actual compilation units `iucv.c` and `af_iucv.c`.

## Risks
Because the two objects are controlled by separate symbols, AF_IUCV must not assume `iucv.o` is always present. Module ordering and exported symbols from `iucv.c` matter when both are modular.

## Test/Build Signals
Build signals are `CONFIG_IUCV`, `CONFIG_AFIUCV`, and combinations where one or both are modules or built-in on S390.
