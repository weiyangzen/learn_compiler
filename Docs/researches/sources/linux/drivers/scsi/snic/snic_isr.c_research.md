# Research: sources/linux/drivers/scsi/snic/snic_isr.c

## Purpose
This file implements MSI-X interrupt handlers and interrupt-vector setup/teardown for `snic`. It handles WQ acknowledgements, firmware I/O completions, and error/notification events.

## Important APIs/Data Structures
The handlers are `snic_isr_msix_wq()`, `snic_isr_msix_io_cmpl()`, and `snic_isr_msix_err_notify()`. Public functions are `snic_request_intr()`, `snic_free_intr()`, `snic_set_intr_mode()`, and `snic_clear_intr_mode()`. It uses `struct snic_msix_entry`, `struct vnic_intr`, PCI MSI-X vector APIs, and `svnic_intr_return_*` helpers.

## Control Flow
Interrupt setup requires available WQ, CQ, and interrupt resources, allocates exactly three MSI-X vectors, records counts and error interrupt offset, and sets vNIC interrupt mode to MSI-X. Requesting interrupts fills names/callbacks/devids for WQ, IO completion, and error notify vectors, then calls `request_irq()` for each vector. ISR handlers update stats, service the relevant queue, return credits/unmask interrupts, log queue errors, and queue link work.

## Dependencies
The file depends on PCI IRQ vector APIs, vNIC interrupt helpers, completion handlers from `snic_io.c` and `snic_scsi.c`, queue error logging from `snic_res.c`, and link-event handling from `snic_main.c`/`snic_ctl.c`.

## Integration Points
`snic_main.c` calls `snic_set_intr_mode()`, `snic_request_intr()`, unmasking, and cleanup helpers during probe/remove. Queue resource initialization in `snic_res.c` uses the interrupt counts and offsets set here.

## Risks
Only MSI-X is supported; INTx/MSI paths intentionally fail. `snic_clear_intr_mode()` resets vNIC mode to INTX after freeing vectors even though the driver otherwise assumes MSI-X. Vector count is fixed to one WQ, one IO completion CQ, and one error/notify vector.

## Test/Build Signals
Runtime signals include successful `pci_alloc_irq_vectors()` with exactly three vectors, successful `request_irq()` calls, WQ and firmware completions draining under load, and link/error notifications entering the error-notify ISR.
