# Research: sources/linux/drivers/crypto/ccp/ccp-dev-v3.c

## Purpose
This file implements the CCP version 3 hardware back end. It allocates key-storage blocks (KSB), translates generic `struct ccp_op` operations into v3 register writes, manages queue interrupts, initializes per-queue resources, and exposes the v3 `ccp_actions` table consumed by the shared device layer.

## Important APIs/Data Structures
- KSB management: `ccp_alloc_ksb`, `ccp_free_ksb`.
- Queue/command execution: `ccp_get_free_slots`, `ccp_do_cmd`.
- Engine translators: `ccp_perform_aes`, `ccp_perform_xts_aes`, `ccp_perform_sha`, `ccp_perform_rsa`, `ccp_perform_passthru`, `ccp_perform_ecc`.
- Interrupt handling: `ccp_disable_queue_interrupts`, `ccp_enable_queue_interrupts`, `ccp_irq_bh`, `ccp_irq_handler`.
- Device lifecycle: `ccp_init`, `ccp_destroy`.
- Exported vdata: `ccpv3_platform`, `ccpv3`.

## Control Flow
At the low level, each `ccp_perform_*` function fills REQ1-REQ6 register values according to the operation type and calls `ccp_do_cmd`. `ccp_do_cmd` decrements the queue’s free-slot count, builds REQ0 control bits including stop-on-complete and interrupt-on-complete when required, serializes register writes under `ccp->req_mutex`, kicks hardware through `CMD_REQ0`, and optionally waits on the queue interrupt waitqueue. On error it logs the command error and deletes queued jobs.

`ccp_init` discovers available queues from `Q_MASK_REG`, allocates a DMA pool per queue, pre-reserves two KSB entries each for key/context use, wires queue-specific register addresses and interrupt masks, requests the shared IRQ, starts one kernel thread per queue, enables interrupts, registers the device globally, then registers the RNG and DMAengine services.

`ccp_destroy` unwinds those resources, stops queue threads, unregisters RNG/DMA, frees IRQs and DMA pools, and fails any remaining queued or backlogged commands with `-ENODEV`.

## Dependencies
- Linux kthread, interrupt, DMA pool, and waitqueue infrastructure.
- Shared CCP device abstractions from `ccp-dev.h` and SP IRQ helpers.

## Integration Points
- Invoked by `ccp-dev.c` through `ccp->vdata->perform`.
- Supplies v3-specific implementations for generic operations requested by `ccp_run_cmd`.
- Works with the shared async command queues and DMAengine registration from common CCP code.

## Risks
- KSB allocation is blocking and shared across queues; stalls or leaks can serialize unrelated commands.
- `ccp_get_free_slots` reads a status register that also resets error information, which the comment itself notes is delicate.
- Interrupt-driven completion and REQ0/REQx programming are tightly ordered; mistakes would cause silent job loss or hangs.

## Test/Build Signals
- Build signals: exports two `ccp_vdata` instances for platform and PCI-style offset layouts.
- Runtime signals: queue availability notices, IRQ allocation failures, KSB wait behavior, and logged hardware error strings.
- Validation should cover AES/SHA/RSA/passthru on v3 hardware, queue-thread wakeups, and teardown with queued work outstanding.
