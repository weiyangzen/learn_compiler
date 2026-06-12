# Research: sources/linux/drivers/pnp/pnpbios/rsparser.c

## Purpose
This file parses and encodes PNPBIOS resource data streams. It converts BIOS small/large resource tags into PNP current resources and possible resource options, and writes selected PNP resources back into BIOS node streams.

## Important APIs/data structures
- Tag constants define PNPBIOS small and large resource items such as IRQ, DMA, port, fixed port, memory, 32-bit memory, vendor, and end tags.
- `pnpbios_parse_allocated_resource_data()` parses current allocated resources.
- Option parsers register possible memory, IRQ, DMA, port, and fixed resources with the PNP core.
- `pnpbios_parse_compatible_ids()` adds compatible PNP IDs.
- Encoding helpers write memory, IRQ, DMA, port, and fixed-resource selections into existing descriptors.
- Public local APIs are `pnpbios_parse_data_stream()`, `pnpbios_read_resources_from_node()`, and `pnpbios_write_resources_to_node()`.

## Control flow
Parsing starts at the BIOS node data stream and walks tags until an end tag or malformed boundary. Allocated-resource parsing adds current resources to the device. Option parsing handles dependent-set tags by creating PNP dependent sets, registers options by descriptor type, copies human-readable names, and adds compatible IDs. Writing walks the node's descriptor stream in original order and fills each supported descriptor from the current PNP resource list counters.

## Dependencies
The file depends on PNP core resource helpers, public resource flags, PNPBIOS node layout from `pnpbios.h`, and ISA IRQ penalty hooks. It shares resource semantics with `manager.c`, which chooses concrete resources.

## Integration points
`pnpbios/core.c` calls this parser during device insertion and runtime get/set callbacks. The generated option lists feed the common PNP resource manager and sysfs option display.

## Risks
BIOS resource streams are variable-length and firmware-supplied; malformed size fields can break parsing if bounds are wrong. Encoding assumes the selected PNP resources correspond to the descriptor order in the existing node. IRQ/DMA/port/memory descriptor limits are legacy and may not represent all modern resources. Some helpers intentionally penalize ISA IRQs to reduce conflicts.

## Test/build signals
Runtime signals include correctly populated PNP resources and options for PNPBIOS nodes, stable behavior on malformed or short descriptor streams, and successful resource writes through the PNP manager or procfs. Unknown or unsupported descriptors should be skipped without corrupting stream alignment.
