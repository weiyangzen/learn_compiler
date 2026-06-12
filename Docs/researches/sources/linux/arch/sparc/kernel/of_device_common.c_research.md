# Research: sources/linux/arch/sparc/kernel/of_device_common.c

## Purpose
This file contains shared Open Firmware device-layer helpers used by both sparc32 and sparc64. It centralizes IRQ/resource lookup from already-created platform devices, basic address translation, and propagation of arch-specific DMA/IOMMU metadata down a device subtree.

## Important APIs and Data Structures
- Exported lookup helpers: `irq_of_parse_and_map()`, `of_address_to_resource()`, and `of_iomap()`.
- Metadata propagation: `of_propagate_archdata()`.
- Generic address helpers: `of_out_of_range()`, `of_bus_default_count_cells()`, `of_bus_default_map()`, `of_bus_default_get_flags()`.
- SBUS helpers: `of_bus_sbus_match()` and `of_bus_sbus_count_cells()`.

## Control Flow
The exported lookup helpers are simple wrappers around already-registered `platform_device` instances: find the platform device by OF node, validate the requested index, and return cached IRQ/resource information or an I/O mapping. `of_propagate_archdata()` recursively copies IOMMU, STC, host-controller, NUMA, and DMA-ops settings from a parent bus device to all OF child devices.

Address translation helpers implement the default `ranges` algorithm used by the 32-bit and 64-bit scanners. `of_bus_default_map()` checks that a child address falls within a `ranges` entry, copies the parent base, and adds the child offset. SBUS matching walks ancestors looking for `sbus`/`sbi` unless a real ranged bus intervenes.

## Dependencies
- Generic OF/platform-device lookup APIs.
- `of_ioremap()` implementation supplied by the arch-specific OF device file.
- Device archdata layout from the SPARC platform-device model.

## Integration Points
- `of_device_32.c` and `of_device_64.c` use these helpers heavily.
- PCI and LEON host drivers consume `irq_of_parse_and_map()` and `of_iomap()`/`of_address_to_resource()`.

## Risks
- These helpers trust that the platform-device scan already populated `archdata` correctly; bad earlier translation becomes bad later lookup.
- `of_propagate_archdata()` assumes every child OF node already has a corresponding platform device.

## Test/Build Signals
- Multiple exported symbols mark this file as common infrastructure.
- There is no initcall; correctness is exercised indirectly by any SPARC OF-based driver using the exported helpers.
