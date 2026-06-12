# Research: sources/linux/drivers/xen/platform-pci.c

## Purpose
This file implements the Xen platform PCI driver used by HVM/PVH guests to set up event-channel callbacks and grant-table shared frames when the platform PCI device is present.

## Important APIs and Data Structures
Global `platform_mmio`, `platform_mmio_alloc`, and `platform_mmiolen` track the device MMIO aperture used for Xen structures. `callback_via` records the HVM callback route. Key functions include `platform_pci_probe()`, `platform_pci_resume()`, `get_callback_via()`, `xen_allocate_irq()`, and `do_hvm_evtchn_intr()`.

## Control Flow
Probe enables the PCI device, validates I/O and MMIO resources, requests BAR regions, stores the MMIO range, and if vector callbacks are unavailable, requests the device IRQ and sets Xen's callback route. It allocates MMIO space for grant frames, sets up auto-translated grant frames, and initializes the grant table. Resume restores the callback route when vector callbacks are not in use.

## Dependencies
The driver depends on Linux PCI, interrupt handling, Xen HVM callback configuration, Xen event upcall handling, Xen grant-table setup, and Xenbus platform support.

## Integration Points
The IRQ handler calls `xen_evtchn_do_upcall()` from the common event-channel core. Grant-table setup integrates with `grant-table.c` through `gnttab_setup_auto_xlat_frames()` and `gnttab_init()`. It is registered as a built-in PCI driver for Xen platform device IDs.

## Risks
The MMIO allocator is simple and panics if allocations exceed the BAR length. If vector callbacks are unavailable, event delivery depends on requesting and pinning the PCI IRQ to CPU0. Probe has several cleanup stages for grant frames, IRQ, BAR regions, and PCI enablement. Callback route calculation differs for ISA IRQs and PCI INTx.

## Test and Build Signals
Build signals include PCI, Xen HVM, grant-table, and event support. Runtime signals include platform PCI probe success, callback setup through vector or PCI interrupt path, event-channel upcalls delivered through the IRQ handler, grant-table initialization succeeding, and resume restoring callbacks without `platform_pci_resume failure`.
