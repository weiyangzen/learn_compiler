# Research: sources/linux/drivers/xen/xen-pciback/pciback_ops.c

## Purpose
`pciback_ops.c` services PCI operations requested by a pcifront guest through the shared Xen PCI page. It performs virtual config-space reads/writes, MSI/MSI-X enable/disable operations, device reset and fake legacy IRQ handling, and event-channel scheduling for frontend requests and AER acknowledgments.

## Important APIs and Data Structures
- `xen_pcibk_reset_device()` disables MSI/MSI-X, PCI devices, bus mastering, and fake IRQ state.
- `xen_pcibk_do_op()` is the workqueue entry for processing frontend operations.
- `xen_pcibk_handle_event()` is the event-channel interrupt handler.
- `xen_pcibk_guest_interrupt()` is the fake shared legacy IRQ handler used to absorb interrupts on behalf of assigned guests.
- `xen_pcibk_enable_msi()`, `xen_pcibk_disable_msi()`, `xen_pcibk_enable_msix()`, and `xen_pcibk_disable_msix()` translate Linux IRQs to Xen PIRQs for the frontend.
- `xen_pcibk_dev_data` fields `enable_intx`, `isr_on`, `ack_intr`, `handled`, and `irq` drive interrupt behavior.

## Control Flow
`xen_pcibk_handle_event()` records the IRQ, marks `_EOI_pending`, and calls `xen_pcibk_test_and_schedule_op()`. If the frontend set `_XEN_PCIF_active`, the backend sets `_PDEVF_op_active` and schedules `op_work`; if an AER operation completed, it wakes `xen_pcibk_aer_wait_queue`. `xen_pcibk_do_op()` loops over pending requests and calls `xen_pcibk_do_one_op()`.

`xen_pcibk_do_one_op()` copies the shared `xen_pci_op`, resolves the guest BDF through the selected backend, dispatches by command, writes error/value results back into shared memory, updates MSI-X vectors when needed, clears `_XEN_PCIF_active`, notifies the frontend, and clears `_PDEVF_op_active`. Config writes can change `enable_intx`; if so, `xen_pcibk_control_isr()` installs or removes the fake legacy IRQ handler.

## Dependencies
This file depends on Xen event channels, Xen PIRQ mapping, Linux PCI/MSI APIs, bit operations, wait queues, and the virtual config-space functions declared in `pciback.h`. It also relies on shared flags defined by `xen/interface/io/pciif.h`.

## Integration Points
It is called by `xen-pciback/xenbus.c` after the frontend event channel is bound. It resolves guest BDFs through `xen_pcibk_get_pci_dev()` implemented by `vpci.c` or the passthrough backend. It updates per-device state allocated in `pci_stub.c`, and its AER wakeup path complements the AER request logic in `pci_stub.c`.

## Risks
The code crosses IRQ and process contexts; config operations are deliberately moved to workqueue context because PCI/ACPI paths can sleep. Late EOI state must be balanced or interrupts can be marked spurious or delayed incorrectly. MSI-X enable copies guest-provided vectors and table entries and must preserve bounds via `SH_INFO_MAX_VEC`. Fake IRQ handling intentionally toggles acknowledgment after repeated interrupts if the line is not shared, which can mask unexpected interrupt behavior.

## Test and Build Signals
Build varies with `CONFIG_PCI_MSI`. Runtime signals include successful config read/write responses in shared memory, correct PIRQ values for MSI/MSI-X operations, no `WARN(eoi, "IRQ while EOI pending")`, balanced late EOI calls, and visible fake IRQ state through the sysfs attributes implemented in `pci_stub.c`.
