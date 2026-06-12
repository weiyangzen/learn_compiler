# Research: sources/linux/arch/arm/xen/Makefile

## Purpose
This makefile collects the ARM Xen paravirtualization support objects into the architecture build.

## Important APIs/data structures
- `obj-y := enlighten.o hypercall.o grant-table.o p2m.o mm.o`: fixed object list for ARM Xen support.

## Control flow
Build-time only. If the parent architecture build selects this directory, kbuild compiles the Xen initialization, hypercall wrappers, grant-table hooks, P2M map, and Xen DMA/memory helpers.

## Dependencies
- Standard kbuild object aggregation.
- Source files in `arch/arm/xen`.

## Integration points
- Produces the ARM-specific Xen backend used by generic Xen core code.

## Risks
- The file itself is simple; build breakage mainly comes from symbol dependencies among the listed objects.

## Test/build signals
- Successful compilation and linkage of all five objects.
