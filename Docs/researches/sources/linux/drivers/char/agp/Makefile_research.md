# Research: sources/linux/drivers/char/agp/Makefile

## Purpose
This Makefile maps AGP Kconfig symbols to the AGP backend core and chipset-specific driver objects. It is the build assembly point for the AGP files in this subset.

## Important APIs/data structures
- `obj-$(CONFIG_AGP) += agpgart.o`
- Per-chipset object rules for `ali-agp.o`, `ati-agp.o`, `amd-k7-agp.o`, `amd64-agp.o`, `alpha-agp.o`, and `efficeon-agp.o`

## Control flow
- `CONFIG_AGP` builds the core backend aggregate.
- Each chipset symbol independently adds its companion probe/configuration driver.

## Dependencies
- Consumes symbols from `drivers/char/agp/Kconfig`.
- Depends on `agpgart.o` being composed from backend/core source files elsewhere in the AGP directory.

## Integration points
- Links the generic backend with the chipset implementations that register PCI or platform AGP bridges.
- Supports mixed builds where multiple chipset drivers coexist and probe their own hardware at runtime.

## Risks
- The file assumes symbol-to-object naming conventions remain stable; any split of the backend aggregate would require coordinated edits.
- Multiple chipset drivers can be built together, so probe guards in each source file must prevent double-claiming unsupported hardware.

## Test/build signals
- Link success of `agpgart.o` and selected chipset objects is the direct signal.
- Runtime validation is chipset driver registration and successful AGP bridge detection on matching hardware.
