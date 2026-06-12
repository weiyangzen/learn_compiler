# Research: sources/linux/include/drm/drm_pciids.h

## Purpose
`drm_pciids.h` is a data header that defines the `radeon_PCI_IDS` macro, a large table fragment of AMD/ATI Radeon PCI device IDs and driver flags for Radeon device binding.

## Important APIs/Data Structures
The header exports one macro, `radeon_PCI_IDS`, expanding to hundreds of PCI ID initializer entries. Each entry has vendor/device/subvendor/subdevice/class fields followed by driver data composed from chip-family constants such as `CHIP_*` and feature flags such as mobility, IGP, and memory-map flags.

## Control Flow
There is no executable control flow in this header. Its control effect occurs at compile time when a Radeon driver includes the macro inside a PCI device ID table. The kernel PCI core then uses the expanded table for probe matching and passes the encoded driver data to the driver.

## Dependencies
Consumers must define or include `PCI_ANY_ID`, the `CHIP_*` family constants, and Radeon flag constants before expanding the macro. The file intentionally has no include guard visible in the first lines and no standalone type definitions, so it is not a self-contained public API header.

## Integration Points
This table integrates with PCI driver registration for Radeon hardware. It is a binding contract between the PCI core's match table format and the Radeon driver's internal chip-family handling.

## Risks
Incorrect IDs or flags can bind unsupported devices, miss supported hardware, or select the wrong chip path. Because this is a macro fragment, syntax errors can surface only in including translation units. Adding entries requires maintaining trailing backslashes and matching the consumer's initializer shape.

## Test/Build Signals
Build validation comes from compiling the Radeon PCI table consumer. Functional signals include PCI modalias generation, probe matching for representative IDs, and driver-data decoding tests for mobility, IGP, and memory-map flag combinations.
