# Research: sources/linux/drivers/vfio/pci/vfio_pci_intrs.c

## Purpose

This file implements VFIO PCI interrupt delivery and IRQ ioctl handling for INTx, MSI, MSI-X, PCIe error, and device request interrupts. It connects PCI interrupts to userspace eventfds, supports INTx masking/unmasking through ioctl and config-space DisINTx emulation, supports dynamic MSI-X allocation, and manages irqfd-based mask/unmask triggers.

## Important APIs and Data Structures

- `struct vfio_pci_irq_ctx` stores per-vector trigger eventfd, irqfd mask/unmask state, name, masked state, and irq-bypass producer.
- `vfio_pci_set_irqs_ioctl()` is the main dispatcher for `VFIO_DEVICE_SET_IRQS`.
- `vfio_pci_intx_mask()` and `vfio_pci_intx_unmask()` are called by config-space emulation and runtime PM.
- `vfio_intx_enable()`, `vfio_intx_disable()`, and `vfio_intx_set_signal()` manage INTx.
- `vfio_msi_enable()`, `vfio_msi_set_vector_signal()`, `vfio_msi_set_block()`, and `vfio_msi_disable()` manage MSI/MSI-X.
- `vfio_pci_set_ctx_trigger_single()` manages error and request eventfds through RCU replacement.
- `vdev->ctx` is an xarray keyed by vector index.

## Control Flow

INTx setup requires no active MSI/MSI-X mode, a connected PCI IRQ, an allocated context, and a request_irq handler. If the device supports PCI 2.3 INTx disable, physical INTx uses `pci_intx()` and shared IRQs; otherwise the IRQ chip is used and the interrupt is exclusive with lazy disable suppressed. The IRQ handler masks pending INTx, records `ctx->masked`, and signals userspace. Unmask either unmasks hardware or resends a pending interrupt to userspace without immediately re-entering the interrupt path.

MSI/MSI-X setup allocates vectors under memory decode enabled, records the active IRQ type, and for MSI computes `msi_qmax` for config-space reporting. Each vector eventfd registration allocates or reuses a Linux IRQ vector, requests the IRQ with `vfio_msihandler()`, registers an irq-bypass producer, and stores the trigger. Disabling all MSI/MSI-X vectors disables virqfds, unregisters vector signals, frees PCI IRQ vectors, and restores NoINTx devices to INTx-disabled state.

`vfio_pci_set_irqs_ioctl()` selects an action handler based on IRQ index and mask/unmask/trigger action. INTx supports mask, unmask, and trigger. MSI/MSI-X only supports trigger in this file. Error and request IRQs register, unregister, or loopback-test RCU-protected eventfds.

## Dependencies

The file depends on PCI IRQ/MSI APIs, Linux eventfd, VFIO irq validation from the core ioctl path, xarray storage in `vdev->ctx`, irq-bypass support, and `vfio_virqfd_*` helpers. It uses memory-lock helpers from the core when allocating or freeing MSI/MSI-X vectors and when refreshing MSI-X messages.

## Integration Points

- `vfio_pci_core_ioctl()` validates userspace IRQ data and calls `vfio_pci_set_irqs_ioctl()` under `vdev->igate`.
- `vfio_pci_config.c` calls INTx mask/unmask when the virtual DisINTx bit changes.
- Runtime suspend/resume in `vfio_pci_core.c` masks and unmasks INTx around low-power states.
- `vfio_pci_core_aer_err_detected()` signals the error eventfd registered here.
- `vfio_pci_core_request()` signals the request eventfd registered here.

## Risks

The interrupt paths cross mutex, spinlock, IRQ handler, virqfd, and eventfd contexts. Incorrect ordering can deadlock or drop references while handlers are active. INTx has split physical and virtual state, and non-PCI-2.3 devices require exclusive IRQ behavior. Dynamic MSI-X vectors are cached until full disable, so partial error unwinding must unregister eventfds without leaking allocated vectors. Error/request eventfds rely on RCU replacement and must not free contexts while readers can still signal them.

## Test and Build Signals

Build with `CONFIG_VFIO_PCI_CORE`, MSI/MSI-X support, and irq-bypass where available. Runtime signals include `VFIO_DEVICE_GET_IRQ_INFO` counts, INTx eventfd trigger/mask/unmask behavior, MSI and MSI-X vector registration and teardown, dynamic MSI-X vector allocation on capable devices, loopback triggering through `DATA_NONE`/`DATA_BOOL`, AER event signaling, request event signaling, and clean shutdown through a zero-count trigger.
