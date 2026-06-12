# Research: sources/linux/arch/sparc/kernel/of_device_32.c

## Purpose
This file implements SPARC32 Open Firmware device-tree scanning and platform-device creation. It translates OF `reg`/`assigned-addresses` properties into Linux resources, derives IRQs, and registers a tree of `platform_device` instances rooted at `/`.

## Important APIs and Data Structures
- Bus translators in `struct of_bus of_busses[]` for PCI, SBUS, AMBAPP, and the default bus.
- Address/resource helpers: `of_match_bus()`, `build_one_resource()`, `use_1to1_mapping()`, `build_device_resources()`.
- Device creation/scanning: `scan_one_device()`, `scan_tree()`, `scan_of_devices()`.
- Debug knob: `of_debug=` boot parameter controlling `of_resource_verbose`.

## Control Flow
At `postcore_initcall()` time, `scan_of_devices()` finds the root OF node, creates a root `platform_device`, and recursively walks child nodes. For each node, `scan_one_device()` allocates a platform device, derives IRQs either from legacy `intr` properties or `interrupts`, computes resources by translating addresses through successive parent bus `ranges` mappings, sets DMA defaults, and registers the device.

Address translation is bus-specific. PCI consumes three address cells and overrides flags based on PCI address space bits; SBUS and AMBAPP use simpler mappings. `use_1to1_mapping()` short-circuits translation for certain intermediate hierarchy nodes lacking `ranges`.

## Dependencies
- Shared bus helpers declared in `of_device_common.h`.
- SPARC IRQ builder hook `sparc_config.build_device_irq()`.
- Generic OF/platform-device registration and DMA-mapping support.

## Integration Points
- Provides the `platform_device` population that LEON and other SPARC32 drivers consume.
- Uses shared OF helper code from `of_device_common.c`.

## Risks
- Resource translation is firmware-description-sensitive; missing or malformed `ranges` can create incorrect physical resources.
- The code stores resources in the per-arch static resource array inside `platform_device`, so incorrect `num_reg` handling would corrupt state.
- This path mixes old-world `intr` properties with newer `interrupts` properties and must keep both working.

## Test/Build Signals
- Activated by `postcore_initcall(scan_of_devices)`.
- Boot parameter `of_debug=` enables verbose resource translation logging.
- Successful platform-device enumeration is the main functional signal.
