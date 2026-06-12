# Research: sources/linux/drivers/char/Makefile

## Purpose
This Makefile aggregates miscellaneous character-driver objects and subdirectories. For the listed subset it is the parent build file that includes `adi.o` and the `agp/` subtree.

## Important APIs/data structures
- `obj-y += agp/`: always descends into the AGP directory, with actual objects there gated by AGP config symbols.
- `obj-$(CONFIG_ADI) += adi.o`: builds the SPARC64 ADI misc driver when enabled.

## Control flow
- Kbuild always enters `drivers/char/agp`, where the AGP-specific Makefile decides what to emit.
- `adi.o` is compiled only when `CONFIG_ADI` is set.

## Dependencies
- Consumes symbols defined in `drivers/char/Kconfig` and `drivers/char/agp/Kconfig`.
- The AGP subtree is built even if no AGP object is selected, because the directory descent itself is unconditional.

## Integration points
- Serves as the build parent for both the ADI device and the AGP backend/chipset drivers in this work item.
- Ensures AGP support lives under the generic char-driver build tree rather than a separate top-level subsystem.

## Risks
- Unconditional descent into `agp/` means AGP Makefile correctness matters even on configurations that do not enable specific AGP drivers.
- The file is shared with many unrelated drivers, so churn here has wide blast radius.

## Test/build signals
- Build success for `adi.o` when `CONFIG_ADI=y`.
- Successful `agpgart` and chipset-object linkage when AGP symbols are enabled.
