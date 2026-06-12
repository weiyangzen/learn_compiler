# Research: sources/linux/drivers/dma/amd/ptdma/ptdma-dev.c

## Purpose
`ptdma-dev.c` implements the classic PTDMA hardware queue, IRQ handling, and passthrough command execution. It is the non-AE4 core engine layer beneath the PTDMA dmaengine interface.

## Important APIs/Data Structures
- Error handling:
  - `pt_error_codes[]`
  - `pt_log_error()`
- Queue control:
  - `pt_start_queue()`
  - `pt_stop_queue()`
  - `pt_core_execute_cmd()`
  - `pt_core_perform_passthru()`
- Completion path:
  - `pt_check_status_trans()`
  - `pt_do_cmd_complete()`
  - `pt_core_irq_handler()`
- Lifecycle:
  - `pt_core_init()`
  - `pt_core_destroy()`

## Control Flow
- `pt_core_init()` creates a DMA pool, programs device-global control registers, allocates coherent queue memory, presets queue register pointers, requests the device IRQ, enables interrupts, registers DMAengine support, and then sets up debugfs.
- `pt_core_perform_passthru()` builds a 32-byte `ptdma_desc` from a `pt_passthru_engine`, toggles queue interrupts based on the request flags, and submits the descriptor through `pt_core_execute_cmd()`.
- Descriptor execution copies the command into the queue ring, advances `qidx`, flushes writes with `wmb()`, updates the tail pointer register, and starts the queue.
- IRQ handling disables queue interrupts, records the interrupt, checks queue status/error bits, acknowledges interrupt status, invokes the pending command callback, and re-enables interrupts.
- Destroy unregisters DMAengine support, disables interrupts, stops the queue, frees coherent memory, and flushes any queued commands with `-ENODEV`.

## Dependencies
- PCI-backed I/O register mapping and IRQ provisioning supplied by `ptdma-pci.c`.
- DMAengine registration supplied by `ptdma-dmaengine.c`.
- Debugfs support from `ptdma-debugfs.c`.

## Integration Points
- `pt_core_perform_passthru()` is the hardware executor used by `ptdma-dmaengine.c` for non-AE4 memcpy operations.
- Error and interrupt state feed debugfs counters and DMAengine status reporting.

## Risks
- The completion path uses a single `pt->tdata.cmd`, so concurrency assumptions are important for classic PTDMA.
- Interrupt enable/disable around each command completion is simple but could become brittle if multiple in-flight semantics ever expand.
- Queue flush-on-error behavior rewrites the head pointer directly after logging the first error.

## Test/Build Signals
- Exported symbols expose the core to other PTDMA pieces.
- Runtime success is visible from IRQ activity, queue execution, DMAengine registration, and debugfs population.
