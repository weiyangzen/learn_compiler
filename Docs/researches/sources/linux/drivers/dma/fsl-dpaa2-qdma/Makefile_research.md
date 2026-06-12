# Research: sources/linux/drivers/dma/fsl-dpaa2-qdma/Makefile

## Purpose
This Makefile binds the `CONFIG_FSL_DPAA2_QDMA` Kconfig symbol to the concrete object files that implement the DPAA2 qDMA driver and its DPDMAI Management Complex command wrapper.

## Important APIs/Data Structures
- `obj-$(CONFIG_FSL_DPAA2_QDMA) += dpaa2-qdma.o dpdmai.o` is the only build rule. It says the feature is implemented by two compilation units:
  - `dpaa2-qdma.o`: DMAEngine-facing driver logic.
  - `dpdmai.o`: Management Complex command marshalling helpers for the DPDMAI object.

## Control Flow
The build-time flow is minimal:
1. Kconfig decides the value of `CONFIG_FSL_DPAA2_QDMA`.
2. If enabled, Kbuild compiles `dpaa2-qdma.c` and `dpdmai.c`.
3. Those objects are linked into the kernel or module as part of the directory build.

## Dependencies
- Depends structurally on the `FSL_DPAA2_QDMA` symbol defined in the sibling `Kconfig`.
- Implicitly depends on headers shared by both objects, especially `dpaa2-qdma.h` and `dpdmai.h`.

## Integration Points
- This file is the build glue between Kconfig and the runtime driver.
- It also encodes an architectural split: the transport/probe/completion logic lives in one object, and the Management Complex protocol bindings live in a separate reusable object.

## Risks
- Because only two objects are listed, adding new implementation files without updating this Makefile would silently produce link or unresolved-symbol failures elsewhere.
- The split assumes `dpdmai.o` remains a pure helper and is always needed when the qDMA driver is enabled.

## Test/Build Signals
- A successful `CONFIG_FSL_DPAA2_QDMA=y/m` build confirms this mapping is still correct.
- Link failures referencing `dpdmai_*` or `dpaa2_qdma_*` symbols are the most direct signal that this file is out of sync with the source layout.
