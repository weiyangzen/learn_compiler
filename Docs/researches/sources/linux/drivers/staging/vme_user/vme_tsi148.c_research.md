# Research: sources/linux/drivers/staging/vme_user/vme_tsi148.c

## Purpose
`vme_tsi148.c` is the PCI bridge driver for the Tundra TSI148/Tempe VME bridge. It binds to the TSI148 PCI ID, maps the chip register block, creates VME framework resources, programs inbound/outbound windows, handles VME/PCI interrupts, runs DMA linked lists, manages location monitors, and registers the bridge with the generic VME framework.

## Important APIs/data structures
The file implements a `struct pci_driver` named `vme_tsi148`. Private state is `struct tsi148_driver` from `vme_tsi148.h`, including MMIO register base, DMA/IACK wait queues, LM callbacks, CR/CSR DMA buffer, an optional flush master image, and serialization mutexes for RMW and software interrupt generation. Callback implementations include master/slave set/get/read/write/rmw, DMA list add/exec/empty, IRQ set/generate, LM set/get/attach/detach, slot lookup, and coherent allocation.

## Control flow
`tsi148_probe()` enables the PCI device, reserves and maps BAR0, validates the vendor ID, initializes queues/locks, installs the shared IRQ handler, allocates resource objects, assigns bridge callbacks, configures CR/CSR space, registers the bridge, and clears board-fail/reset status. Top-level IRQ handling reads enabled pending interrupts, dispatches to DMA, LM, mailbox, PCI error, VME error, IACK, and VIRQ subhandlers, then clears serviced bits. Master/slave setup computes register base/bounds/offsets and writes big-endian TSI148 registers. DMA creates big-endian linked-list descriptors, maps them for DMA, points the channel to the first descriptor, starts DGO, and waits for completion.

## Dependencies
The driver depends on PCI, MMIO accessors, DMA mapping/coherent allocation, wait queues, interrupts, endian helpers, and the VME framework. It includes `vme_tsi148.h` for all register offsets and bit definitions.

## Integration points
It is the concrete provider behind `vme.c` for real TSI148 hardware. `vme_user.c` can consume its master/slave resources. Optional `err_chk` integrates with `vme_register_error_handler()` and uses a reserved CR/CSR master window to flush posted writes.

## Risks
Hardware programming is alignment-sensitive; invalid size/base/offset alignment returns errors after partial resource allocation cleanup. `tsi148_dma_busy()` returns 0 when busy and 1 when idle, which is correct for wait predicates but counterintuitive. Pending DMA is not implemented and concurrent submissions return `-EBUSY`. Some capabilities are incomplete, including broadcast select registers and mailbox API exposure. Error-checking consumes one master window and adds paths that must be kept in sync with CR/CSR setup/teardown.

## Test/build signals
Build requires TSI148 register macros and VME framework symbols. Runtime signals include PCI probe, BAR0 mapping and vendor check, successful IRQ request, CR/CSR offset logging, bridge registration, resource allocation by clients, interrupt service without `IRQ_NONE` storms, and DMA completion without DSTA VME bus errors.
