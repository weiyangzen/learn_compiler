# Research: sources/linux/drivers/uio/uio_dmem_genirq.c

## Purpose
This file implements a generic platform UIO driver with interrupt masking and dynamically allocated coherent DMA memory regions. It extends the generic IRQ UIO pattern by allocating DMA buffers on first open and freeing them after the last release.

## Important APIs and Data Structures
`struct uio_dmem_genirq_platdata` stores UIO info, IRQ disable state, platform device, dynamic-memory map start/count, allocation mutex, and open reference count. Important callbacks are `uio_dmem_genirq_open()`, `uio_dmem_genirq_release()`, `uio_dmem_genirq_handler()`, `uio_dmem_genirq_irqcontrol()`, and `uio_dmem_genirq_probe()`.

## Control Flow
Probe obtains platform data or creates minimal OF-based UIO info, validates interrupt configuration, sets a 32-bit coherent DMA mask, resolves an IRQ if present, marks level IRQs disable-unlazy, converts memory resources into fixed `UIO_MEM_PHYS` maps, appends platform-requested dynamic `UIO_MEM_DMA_COHERENT` maps, installs UIO callbacks, enables runtime PM, and registers with devm UIO. Open allocates coherent buffers for dynamic maps only when transitioning from zero users and resumes the device. Release runtime-suspends and frees buffers when the reference count reaches zero.

## Dependencies
The driver depends on platform devices, UIO core, DMA coherent APIs, runtime PM, IRQ trigger helpers, OF/platform data, and `linux/platform_data/uio_dmem_genirq.h`.

## Integration Points
It registers platform driver `uio_dmem_genirq`. Userspace receives fixed MMIO maps plus DMA-coherent maps that become valid after open. IRQ handling disables the interrupt in the controller and expects userspace to acknowledge hardware and use UIO write/irqcontrol to re-enable it.

## Risks
The code dereferences platform data before the OF allocation path fully substitutes all fields; OF use must still provide dynamic-region metadata or avoid dynamic regions. Dynamic map addresses are set to `DMEM_MAP_ERROR` when unallocated, so userspace must open before mmap. Shared IRQs are rejected because interrupt acknowledgment is delegated to userspace. DMA mask is fixed at 32 bits.

## Test and Build Signals
Build requires `CONFIG_UIO_DMEM_GENIRQ` and UIO core. Runtime signals include fixed maps from platform resources, dynamic coherent maps allocated on first open, proper refcounted free on last close, runtime PM get/put balance, IRQ disable/re-enable behavior through UIO writes, and no lazy-unmask repeats on level IRQs.
