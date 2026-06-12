# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-bus.h

## Purpose
This header defines the IPU6 internal auxiliary-device abstraction used by core and functional block drivers. It carries per-child firmware, DMA, MMU, platform, and interrupt-dispatch state.

## Important APIs/data structures
`struct ipu6_bus_device` embeds `struct auxiliary_device` and stores driver data, list linkage, platform data, MMU pointer, parent `struct ipu6_device`, buttress control descriptor, firmware pointer, firmware scatter-gather table, and CPD package-directory DMA state. `struct ipu6_auxdrv_data` defines optional hard and threaded ISR callbacks plus a thread wake flag. Helper macros convert between `struct device`, `struct auxiliary_device`, and IPU6 bus devices.

## Control flow
The header itself only provides declarations and conversion macros. Its structures are filled by `ipu6-bus.c`, consumed by auxiliary block drivers, and passed to DMA, CPD, buttress, and firmware communication helpers.

## Dependencies
It depends on Linux auxiliary bus, container helpers, device, IRQ return, list, scatterlist, and type headers. It forward-declares firmware, PCI, and buttress control objects.

## Integration points
Every listed IPU6 core helper uses this type as its common device handle. ISRs dispatched by buttress call into `ipu6_auxdrv_data`, DMA maps through `adev->mmu`, CPD stores package-directory state in `adev`, and firmware communication uses `adev` to allocate shared DMA memory.

## Risks
Because this structure crosses module boundaries, ownership rules matter: firmware scatterlists and package directories must be unmapped/freed by the matching helpers, and `pdata` is freed by the bus release callback. Incorrect `auxdrv_data` can make buttress IRQ dispatch drop interrupts or wake a missing threaded handler.

## Test/build signals
Compile signals are successful inclusion from core and ISYS files. Runtime signals are successful auxiliary driver probe, IRQ callback dispatch, firmware mapping, and package-directory lifecycle using the fields declared here.
