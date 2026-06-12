# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/mbox_init.c

## Purpose
Implements CN20K RVU mailbox memory allocation, PF/VF mailbox interrupt handlers, interrupt registration, interrupt enable/disable, mailbox region lookup, cleanup, and selected interrupt-context allocation support.

## Important APIs/Data Structures
- IRQ handlers: `cn20k_afvf_mbox_intr_handler()` and `cn20k_mbox_pf_common_intr_handler()`.
- Registration: `cn20k_register_afvf_mbox_intr()` and `cn20k_register_afpf_mbox_intr()`.
- Interrupt mask control: `cn20k_rvu_enable_mbox_intr()`, `cn20k_rvu_unregister_interrupts()`, `cn20k_rvu_disable_afvf_intr()`, and `cn20k_rvu_enable_afvf_intr()`.
- Mailbox memory APIs: `cn20k_rvu_mbox_init()`, `cn20k_rvu_get_mbox_regions()`, `cn20k_free_mbox_memory()`, and internal `rvu_alloc_mbox_memory()`.
- `cn20k_mbox_ops` supplies CN20K PF and AF/VF interrupt handlers.
- `rvu_alloc_cint_qint_mem()` allocates CINT/QINT hardware context memory for selected non-OTX2/non-CN20K cases.

## Control Flow
Mailbox initialization first checks `is_cn20k()`, installs CN20K mailbox ops, programs mailbox size registers, allocates qmem-backed contiguous mailbox memory, and writes IOVA base addresses into RVU mailbox registers. Region lookup maps qmem physical bases back to kernel virtual addresses per PF/VF mailbox slot.

PF and VF mailbox interrupts clear status bits, trace nonzero interrupts, synchronize with mailbox memory using barriers, and queue mailbox work via function pointers in `rvu_irq_data`. Registration allocates per-vector IRQ data, fills status register/start/count metadata, names IRQs, requests MSI-X vectors, and marks them allocated.

Enable/disable helpers clear pending bits and set or clear interrupt enable bits for PF, VF, FLR, and VFME sources across the first and second 64-device banks.

## Dependencies
Uses Linux IRQ APIs, PCI vectors, qmem allocation, RVU register access helpers, CN20K register definitions from `reg.h`, mailbox types from `mbox.h`, tracing from `rvu_trace.h`, and `api.h`.

## Integration Points
The generic RVU AF driver calls these functions through CN20K-specific paths. Interrupt handlers feed the common `rvu_queue_work()` mailbox processing queues. Mailbox memory is shared between AF/PF/VF through hardware BAR aliasing and qmem IOVA programming.

## Risks
- Interrupt vector ranges and `start`/`mdevs` partitioning must match CN20K hardware; wrong values lose mailbox notifications.
- Mailbox memory region lookup uses `phys_to_virt()` on qmem base addresses, so allocation type and address assumptions are important.
- Error paths after partial IRQ registration return immediately and rely on broader cleanup to free already registered vectors.
- `rvu_alloc_mbox_memory()` returns success for unknown types without allocation, which callers must not misinterpret.

## Test/Build Signals
Build signals include successful link of CN20K AF support. Runtime signals include mailbox interrupts traced for PF/VF messages, mailbox work being queued, successful PF/VF mailbox negotiation, correct interrupt masking for more than 64 VFs, and qmem cleanup on unload.
