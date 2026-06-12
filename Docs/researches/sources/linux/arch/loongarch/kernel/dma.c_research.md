# Research: sources/linux/arch/loongarch/kernel/dma.c

## Purpose
Initializes LoongArch DMA cache-coherency policy and default dma operations selection.

## Important APIs/Data Structures
Key types: `device`, `bus_dma_region`.

## Control Flow
The unit is an initialization shim that sets architecture DMA policy once early platform memory/cache facts are known.

## Dependencies
Direct dependencies visible in this file include `linux/acpi.h`, `linux/dma-direct.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
