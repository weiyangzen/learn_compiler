# Research: sources/linux/include/linux/uio_driver.h

## Purpose
This header declares the Userspace I/O driver interface, letting simple device drivers expose memory regions, port I/O regions, interrupts, and callbacks through the UIO core.

## Important APIs/Data Structures
Main structures are `struct uio_mem`, `struct uio_port`, `struct uio_device`, and `struct uio_info`. APIs include `uio_register_device`, `devm_uio_register_device`, `uio_unregister_device`, and `uio_event_notify`. Constants classify memory (`UIO_MEM_PHYS`, `UIO_MEM_LOGICAL`, `UIO_MEM_VIRTUAL`, `UIO_MEM_IOVA`, `UIO_MEM_DMA_COHERENT`), ports, and IRQ modes.

## Control Flow
Drivers fill `uio_info`, register it, and then UIO core uses callbacks for IRQ handling, mmap preparation, open/release, and IRQ control. Event notification increments state and wakes/polls userspace through the core.

## Dependencies
It depends on the device model, filesystem types, interrupts, modules, wait queues, atomics, mutexes, and VM area descriptors.

## Integration Points
Platform and PCI drivers use it when userspace owns device policy while kernel code supplies safe mapping and interrupt plumbing.

## Risks
Misclassified memory can expose invalid or unsafe mappings. DMA coherent mode is explicitly legacy. Callback lifetime must outlive registration.

## Test/Build Signals
Signals include UIO driver builds, devm unregister paths, interrupt delivery tests, mmap tests, and userspace polling on `/dev/uioX`.
