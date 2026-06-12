# Research: sources/linux/drivers/net/arcnet/Makefile

## Purpose
This Makefile maps ARCnet Kconfig symbols to the ARCnet core, encapsulation modules, and hardware-specific chipset drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_ARCNET) += arcnet.o` builds the device-independent ARCnet core.
- Protocol modules include `rfc1201.o`, `rfc1051.o`, `arc-rawmode.o`, and `capmode.o`.
- Hardware drivers include COM90xx, RIM I, COM20020 core, and COM20020 bus variants.

## Control Flow
There is no runtime control flow. Kbuild includes objects based on resolved config symbols, allowing the core, protocols, and bus drivers to be built independently as modules or built-ins.

## Dependencies
The file depends on symbols from `drivers/net/arcnet/Kconfig` and on exported symbols shared between `arcnet.o`, protocol modules, and chipset drivers.

## Integration Points
Protocol modules register `struct ArcProto` implementations with the core's protocol map. Chipset modules call ARCnet allocation/open/interrupt helpers and supply hardware callbacks.

## Risks
Protocol and hardware modules depend on core exports, so build/link ordering and module dependencies matter. Selecting a chipset driver without a useful encapsulation module can leave devices unable to exchange expected traffic.

## Test/Build Signals
ARCnet build tests should compile representative core/protocol/chipset combinations. Runtime module loading should resolve exports such as `arcnet_interrupt`, `alloc_arcdev`, and `arcnet_unregister_proto`.
