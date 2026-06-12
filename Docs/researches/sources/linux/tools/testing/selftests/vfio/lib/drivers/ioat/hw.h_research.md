# Research: sources/linux/tools/testing/selftests/vfio/lib/drivers/ioat/hw.h

## Purpose
Defines IOAT DMA hardware descriptor layouts, device IDs, version constants, operation codes, and descriptor-size constants used by the IOAT VFIO driver.

## Important APIs/Data Structures
Provides `struct ioat_dma_descriptor`, XOR/PQ/update/raw descriptor types, descriptor extension structures, `IOAT_OP_COPY` and related opcodes, version constants, and Intel IOAT PCI IDs.

## Control Flow
No executable flow. The IOAT driver writes these packed descriptor layouts into DMA-visible memory and points hardware registers at them.

## Dependencies
Depends on fixed-width integer types and the hardware ABI for Intel IOAT DMA engines.

## Integration Points
Consumed by `ioat.c` for copy descriptor construction and by tests indirectly through libvfio driver ops.

## Risks
Descriptor layout must match hardware exactly; padding or bitfield changes can break DMA. The header includes many capabilities not exercised by the small selftest driver.

## Test/Build Signals
Compile-time use by `ioat.c`; runtime signal is successful IOAT memcpy completion without channel errors.
