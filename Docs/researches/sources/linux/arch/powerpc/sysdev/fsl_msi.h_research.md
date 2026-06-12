# Research: sources/linux/arch/powerpc/sysdev/fsl_msi.h

## Purpose
Defines Freescale MSI controller constants and the `struct fsl_msi` state container shared by the MSI implementation and related PCI code.

## Important APIs/Data Structures
Important constants cover the number of MSI registers, IRQs per register, feature selectors for MPIC/IPIC/VMPIC backends, and the PIC1 endianness erratum flag. `struct fsl_msi` contains the IRQ domain, cascade parent IRQs, MSIIR addressing parameters, mapped register base, feature bits, cascade descriptors, allocation bitmap, list linkage, and OF phandle.

## Control Flow
No executable logic. The fields define how `fsl_msi.c` allocates hwirqs, composes MSI messages, and routes shared-register interrupts through per-register cascade handlers.

## Dependencies
Depends on OF types and the generic `msi_bitmap` allocator.

## Integration Points
Included by `fsl_msi.c` and any nearby code that needs Freescale MSI state/limits.

## Risks
Bit shifts and maximum counts encode hardware register layout; mismatches directly break hwirq numbering and cascade dispatch.

## Test/Build Signals
Build success indicates the structure and constants satisfy `fsl_msi.c`. Runtime validation comes from correct MSIIR encoding and domain allocation behavior.
