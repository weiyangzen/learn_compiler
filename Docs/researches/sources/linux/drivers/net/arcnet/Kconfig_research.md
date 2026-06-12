# Research: sources/linux/drivers/net/arcnet/Kconfig

## Purpose
This Kconfig file defines ARCnet core support, packet encapsulation modules, and chipset/bus drivers for COM90xx, RIM I, COM20020 ISA/PCI/PCMCIA hardware.

## Important APIs/Data Structures
- `ARCNET` gates the entire ARCnet subsystem and depends on network devices, ISA/PCI/PCMCIA availability, and I/O port support.
- Encapsulation symbols include `ARCNET_1201`, `ARCNET_1051`, `ARCNET_RAW`, and `ARCNET_CAP`.
- Hardware symbols include `ARCNET_COM90xx`, `ARCNET_COM90xxIO`, `ARCNET_RIM_I`, `ARCNET_COM20020`, `ARCNET_COM20020_ISA`, `ARCNET_COM20020_PCI`, and `ARCNET_COM20020_CS`.

## Control Flow
There is no runtime control flow. Symbol choices determine which protocol modules and chipset drivers are built, and dependency clauses restrict unsupported bus/chip combinations.

## Dependencies
The menu depends on `NETDEVICES`, one of `ISA || PCI || PCMCIA`, and `HAS_IOPORT`. COM20020 core depends on `LEDS_CLASS`; ISA/PCI/PCMCIA variants depend on COM20020 plus their bus support.

## Integration Points
The symbols feed `sources/linux/drivers/net/arcnet/Makefile`. Help text also documents the user-visible module names and points to ARCnet documentation.

## Risks
ARCnet requires both the core and a suitable chipset driver; enabling only encapsulation support does not bind hardware. Some options are explicitly old or untested, especially RIM I, so Kconfig can expose code paths with limited runtime validation.

## Test/Build Signals
Build coverage comes from ARCnet symbol combinations. Hardware validation requires matching ISA/PCI/PCMCIA devices and selecting at least one encapsulation protocol useful for the target network.
