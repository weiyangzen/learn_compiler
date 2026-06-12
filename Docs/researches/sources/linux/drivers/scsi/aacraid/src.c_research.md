# Research: sources/linux/drivers/scsi/aacraid/src.c

## Purpose

`src.c` implements the PMC SRC/SRCv miniport for newer AAC controllers. It handles MSI/MSI-X and INTx interrupts, reply queue processing, SRC synchronous commands, message delivery, BAR mappings for Tupelo/Denali layouts, soft and hardware reset flows, communication selection, adapter initialization, and device-register mode control.

## Important APIs and Data Structures

- Interrupt and register control: `aac_src_intr_message`, `aac_src_disable_interrupt`, `aac_src_enable_interrupt_message`, `src_sync_cmd`, `aac_src_access_devreg`, and `aac_src_get_sync_status`.
- Delivery and startup: `aac_src_deliver_message`, `aac_src_start_adapter`, and `aac_src_select_comm`.
- Mapping/init: `aac_src_ioremap`, `aac_srcv_ioremap`, `aac_src_init`, and `aac_srcv_init`.
- Reset helpers: `aac_src_soft_reset`, `aac_src_restart_adapter`, `aac_send_iop_reset`, `aac_send_hardware_soft_reset`, `aac_set_intx_mode`, `aac_clear_omr`, and `aac_is_ctrl_up_and_running`.
- Key structures include `struct aac_dev`, `struct aac_msix_ctx`, `struct src_registers`, `union aac_init`, host reply queues `host_rrq`, `host_rrq_idx`, per-vector `rrq_outstanding`, `struct fib`, `struct aac_fib_xporthdr`, and native HBA request structures.

## Control Flow

SRC initialization maps BAR0/BAR1, installs sync and interrupt-disable operations, optionally performs reset, checks firmware status bits, waits for `KERNEL_UP_AND_RUNNING`, installs adapter operations, selects `AAC_COMM_MESSAGE`, clears interrupts, calls `aac_init_adapter`, verifies the negotiated SRC communication type, enables MSI or MSI-X as appropriate, registers IRQs, enables interrupts, and starts the adapter with an init structure address. `aac_src_init` supports message type 1, while `aac_srcv_init` supports message type 2 or 3 and includes flash-update and fast soft-reset handling.

The interrupt handler receives an `aac_msix_ctx`, determines INTx/MSI/MSI-X mode, handles sync completions, handles AIF notifications, and drains the host reply queue for the vector. Reply queue entries contain a handle with a toggle bit and fast-response bits; after decoding, it calls `aac_intr_normal`, clears the RRQ slot, and advances within the vector's RRQ segment.

FIB delivery writes either native HBA requests to the native inbound queue or classic FIB/XPORT requests to the regular inbound queue. With multi-vector MSI-X, it chooses a reply vector, updates native `reply_qid`/`request_id` or classic FIB `Handle`, increments per-vector outstanding counters, computes the 128-byte size encoding, and writes a 64-bit queue address through `writeq` or locked high/low register writes.

Reset chooses between IOP reset and hardware soft reset based on firmware state, SA firmware mode, and requested reset bits. It can dump firmware FIBs, notify firmware, drop I/O, switch back to INTx, clear OMR state, ring reset bits, wait for the controller to return to `KERNEL_UP_AND_RUNNING`, and extend startup timeout.

## Dependencies

This file depends on Linux PCI, interrupts, delays, completions, spinlocks, SCSI host APIs, and memory-mapped I/O. It relies on `aacraid.h` for SRC register layout, constants, operation wrappers, FIB/native HBA formats, and device option bits. It calls shared completion and IRQ helpers from `dpcsup.c` and `commsup.c`, including `aac_intr_normal`, `aac_acquire_irq`, and common adapter initialization helpers.

## Integration Points

- `linit.c` maps PMC Series 6 to `aac_src_init` and Series 7/8 to `aac_srcv_init`.
- `commsup.c` calls `aac_src_deliver_message` indirectly through `adapter_deliver` for both classic and native HBA FIBs.
- `aac_acquire_irq`/`aac_free_irq` in `commsup.c` use `aac_msix_ctx` entries that this file's interrupt handler expects.
- AIF handling is bridged into `aac_intr_normal`; SA firmware uses scratch/event bits while non-SA SRC firmware uses an `AifRequest` FIB.
- Resume and PCI recovery in `linit.c` call `aac_src_access_devreg` and `aac_src_start_adapter` through adapter operation wrappers.

## Risks

- MSI/MSI-X/INTx mode handling is stateful; a missed mode transition can leave sync or AIF bits uncleared.
- Reply queue vector assignment mutates request handles and native HBA request IDs, so send and completion decoding must agree on bit layout.
- Message type 1/2/3 formats differ in FIB header and XPORT handling; using the wrong format can give firmware an invalid DMA address.
- Reset paths depend on firmware option bits and may intentionally drop I/O; callers must have blocked/quiesced the SCSI host.
- `aac_srcv_ioremap` unmaps only BAR0 on size zero even though it maps BAR1, which is a cleanup detail to scrutinize during maintenance.
- Soft reset temporarily sets `in_soft_reset` and may infer MSI state from OMR, so concurrent sync operations would be unsafe.

## Test and Build Signals

Build signals include valid SRC/SRCv register definitions, native HBA structures, and `writeq` fallback compilation. Runtime signals include successful initialization for Series 6 versus Series 7/8 communication types, correct MSI-X vector count negotiation, nonzero RRQ completions under load, AIF processing, native HBA command completion, reset recovery for both IOP and soft reset paths, suspend/resume resource reacquisition, and clean interrupt teardown.
