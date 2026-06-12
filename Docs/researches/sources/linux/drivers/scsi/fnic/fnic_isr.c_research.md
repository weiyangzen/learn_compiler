# Research: sources/linux/drivers/scsi/fnic/fnic_isr.c

## Purpose

`fnic_isr.c` selects, requests, frees, and implements interrupt handlers for fnic legacy INTx, MSI, and MSI-X modes. It routes queue completions, receive completions, link notifications, and queue error notifications to the appropriate fnic service routines.

## Important APIs/Data Structures

- `fnic_set_intr_mode()` tries MSI-X first, then MSI, then legacy INTx, updating fnic queue/CQ/interrupt counts to match the chosen mode.
- `fnic_set_intr_mode_msix()` allocates MSI-X vectors and computes `copy_wq_base`, `wq_copy_count`, `wq_count`, `cq_count`, `intr_count`, and `err_intr_offset`.
- `fnic_request_intr()` registers handlers and fills `fnic->msix[]` metadata for per-vector names and device IDs.
- `fnic_free_intr()` releases requested IRQs according to the active interrupt mode.
- ISR handlers call `fnic_wq_copy_cmpl_handler()`, `fnic_wq_cmpl_handler()`, `fnic_rq_cmpl_handler()`, `fnic_handle_link_event()`, and `fnic_log_q_error()`.

## Control Flow

INTx reads the legacy pending-bit array, returns credits for notification/error/dummy/queue bits, handles link and errors, then drains copy-WQ, raw-WQ, and RQ work before unmasking the shared interrupt. MSI has one vector and polls all completion classes. MSI-X splits RQ, raw WQ, each copy WQ, and error/notify work across vectors. The copy-WQ MSI-X handler maps an IRQ number back to a vector index and passes that index to the completion handler. Error/notify MSI-X returns all credits, logs queue errors, and queues link handling.

Interrupt-mode setup mutates resource counts before vNIC resources are allocated. MSI-X requests an affinity-aware range, accepts reduced vector counts if at least the minimum is present, and reduces copy queues accordingly. Fallback MSI/INTx collapse operation to one RQ, one raw WQ, one copy WQ, three CQs, and either one or three interrupt controls.

## Dependencies

This file depends on Linux PCI IRQ vector APIs, vNIC interrupt/device APIs, fnic queue completion handlers in `fnic_fcs.c` and `fnic_scsi.c`, and fnic stats counters.

## Integration Points

`fnic_probe()` calls resource counting, then `fnic_set_intr_mode()`, then `fnic_alloc_vnic_resources()`, then `fnic_request_intr()`. `fnic_remove()` and error paths call `fnic_free_intr()` and `fnic_clear_intr_mode()`. `fnic_res.c` consumes the selected counts and interrupt offsets when initializing queues, CQs, and interrupt controls.

## Risks

MSI-X vector reduction changes the number of copy WQs and host hardware queues; SCSI queue mapping must match the final `wq_copy_count`. The copy-WQ ISR contains fallback lookup logic when IRQ arithmetic does not line up, but it still assumes the vector exists in `fnic->msix[]`. INTx uses shared interrupt handling and returns `IRQ_NONE` when the PBA is empty. Interrupt handlers update stats and process completions in hard IRQ context, so called routines must be IRQ-safe or bounded.

## Test/Build Signals

Build coverage should include PCI MSI/MSI-X APIs. Runtime signals include successful probe in MSI-X, MSI, and INTx environments; correct `nr_hw_queues` and CPU queue mapping; interrupt counts increasing; CQ work draining; link events reaching workqueues; and clean IRQ release on probe failure/remove.
