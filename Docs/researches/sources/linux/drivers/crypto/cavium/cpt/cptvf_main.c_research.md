# Research: sources/linux/drivers/crypto/cavium/cpt/cptvf_main.c

## Purpose
- Implements the CPT virtual-function PCI driver: software queue allocation, VF register initialization, interrupt handling, PF handshake, and crypto registration.

## Important APIs/Data Structures
- Queue/resource helpers: `alloc_command_queues()`, `alloc_pending_queues()`, `init_worker_threads()`, and the corresponding cleanup functions.
- Register helpers: `cptvf_write_vq_ctl()`, `cptvf_write_vq_doorbell()`, `cptvf_write_vq_saddr()`, `cptvf_write_vq_done_ack()`, and the interrupt enable/clear helpers.
- Interrupt handlers: `cptvf_misc_intr_handler()` for mailbox/error interrupts and `cptvf_done_intr_handler()` for completion interrupts.
- Device lifecycle entry points: `cptvf_probe()`, `cptvf_remove()`, and `cptvf_shutdown()`.

## Control Flow
- `cptvf_probe()` enables PCI resources, maps BAR0, allocates MSI-X vectors, requests the MISC IRQ, enables mailbox/software-error interrupts, verifies PF readiness, initializes command/pending queues plus tasklets, tells the PF the VQ length/group/priority, requests the DONE IRQ, sets IRQ affinity, sends `VF_UP`, and finally calls `cvm_crypto_init()`.
- `cptvf_device_init()` programs the queue base address, coalescing thresholds, inflight tracking, and queue enable bit, then marks the VF ready.
- DONE interrupts acknowledge the completion count and schedule a tasklet that calls `vq_post_process()`.
- Remove/shutdown sends `VF_DOWN`, tears down IRQs and affinity hints, cleans software queues, disables PCI resources, and unregisters crypto algorithms.

## Dependencies
- Uses Linux PCI, interrupt, tasklet, DMA-coherent, cpumask, and module APIs.
- Depends on mailbox helpers in `cptvf_mbox.c`, request processing in `cptvf_reqmanager.c`, and algorithm registration in `cptvf_algs.c`.

## Integration Points
- This is the orchestration layer for all VF-side modules.
- PF/VF mailbox success is a prerequisite for queue programming because queue length, group binding, and priority are all confirmed by the PF.

## Risks
- Cleanup paths are asymmetric: several probe failures free the MISC IRQ but not every partially allocated resource, and the DONE IRQ is not always explicitly freed on all error exits.
- The implementation is single-queue by design even though many helpers are array-shaped.
- `free_pending_queues()` returns after freeing the first queue, which is harmless under one-queue operation but incorrect if the queue count ever increases.

## Test/Build Signals
- Build signal: this file supplies the VF PCI driver and must link with mailbox, request manager, and crypto code.
- Runtime signal: a successful VF probe requires PF responses, IRQ setup, queue DMA allocation, and crypto algorithm registration to all succeed in sequence.
