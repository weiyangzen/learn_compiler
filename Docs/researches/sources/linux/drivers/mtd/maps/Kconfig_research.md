# Research: sources/linux/drivers/mtd/maps/Kconfig

## Purpose
This Kconfig file defines the MTD mapping-driver menu: generic physmap support, OF/platform variants, GPIO-assisted addressing, and numerous board/bus-specific map drivers.

## Important APIs/Data Structures
The key symbols are `MTD_COMPLEX_MAPPINGS`, `MTD_PHYSMAP`, `MTD_PHYSMAP_OF`, `MTD_PHYSMAP_*` platform helpers, `MTD_PCI`, `MTD_PCMCIA`, `MTD_PLATRAM`, and many fixed-board symbols such as `MTD_AMD76XROM`, `MTD_LANTIQ`, and `MTD_NETSC520`. These symbols control which map drivers and helper objects are compiled.

## Control Flow
The file uses dependencies to expose only meaningful drivers for architecture, bus, and chip-driver combinations. For example, BIOS ROM drivers depend on x86 and JEDEC probing, `MTD_PCI` depends on PCI and complex mappings, and `MTD_PHYSMAP_GPIO_ADDR` depends on physmap plus GPIOLIB and complex mappings.

## Dependencies
The whole menu depends on `MTD!=n` and `HAS_IOMEM`. Individual entries select or depend on chip probes such as CFI, JEDEC, ROM, RAM, and LPDDR, and on platform frameworks like OF, PCMCIA, PCI, MFD syscon, ARM, or LANTIQ.

## Integration Points
These symbols feed `drivers/mtd/maps/Makefile`, deciding which source files are part of the build and which optional physmap helpers are linked into `physmap.o`.

## Risks
Map drivers are often hardware-specific and dangerous when they expose BIOS flash for writing. Several help texts warn about reprogramming firmware. Dependency drift can hide drivers from valid platforms or permit builds without required chip probes.

## Test/Build Signals
Configuration tests should verify symbol visibility under representative x86, ARM, OF, PCI, PCMCIA, and COMPILE_TEST configurations. Build success proves the dependency graph covers required headers and helper objects.
