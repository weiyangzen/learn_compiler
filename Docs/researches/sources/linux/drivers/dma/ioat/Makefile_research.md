# Research: sources/linux/drivers/dma/ioat/Makefile

## Purpose
This Makefile fragment declares how the Intel I/OAT DMA driver is built within the kernel DMA subsystem. It conditionally enables the `ioatdma` composite object when `CONFIG_INTEL_IOATDMA` is selected and lists the constituent source files.

## Important APIs/Data Structures
- `obj-$(CONFIG_INTEL_IOATDMA) += ioatdma.o` ties the driver to the Kconfig option.
- `ioatdma-y := init.o dma.o prep.o dca.o sysfs.o` defines the object aggregation list for the final `ioatdma.o`.

## Control Flow
- There is no runtime control flow here; the only flow is build-time:
- if `CONFIG_INTEL_IOATDMA` is enabled, kbuild links `init.o`, `dma.o`, `prep.o`, `dca.o`, and `sysfs.o` into the `ioatdma` built object.
- if the config option is disabled, none of those files contribute to the build via this Makefile entry.

## Dependencies
- Depends on kernel kbuild semantics for composite objects.
- Establishes that `dca.c` is not standalone; it is compiled as part of the broader I/OAT DMA driver.

## Integration Points
- This file is the build-time integration point that pulls `dca.c` together with the rest of the I/OAT implementation.
- It also implies that features exposed in `dca.c` depend on the rest of the `ioatdma` driver being selected and built.

## Risks
- The file is minimal, so risks are mainly maintenance risks: forgetting to add or remove a source file here would silently desynchronize the build from the intended driver composition.
- Because `dca.o` is listed unconditionally within `ioatdma-y`, any compile failure in `dca.c` breaks the entire I/OAT driver build when the config is enabled.

## Test/Build Signals
- The primary signal is successful kbuild resolution of `ioatdma.o` when `CONFIG_INTEL_IOATDMA=y/m`.
- Missing-object or unresolved-symbol build errors would immediately show if this aggregation list is wrong.
