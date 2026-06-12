# Research: sources/linux/drivers/dma/amd/ae4dma/ae4dma-dev.c

## Purpose
`ae4dma-dev.c` contains AE4-specific engine bring-up and command-completion handling. It bridges AE4 hardware queues into the PTDMA dmaengine layer.

## Important APIs/Data Structures
- Module parameter: `max_hw_q`
- `struct ae4_cmd_queue` and `struct ae4_device` from `ae4dma.h`
- Core functions:
  - `ae4_core_init()`
  - `ae4_pending_work()`
  - `ae4_core_irq_handler()`
  - `ae4_destroy_work()`

## Control Flow
- `ae4_core_init()` programs the maximum queue count, allocates coherent queue memory per AE4 queue, requests one IRQ per queue, writes queue base/size registers, starts one ordered workqueue per queue, and finally registers PTDMA dmaengine support plus debugfs.
- Hardware IRQs increment per-queue interrupt counters, acknowledge AE4 interrupt status, and wake the queue waitqueue.
- `ae4_pending_work()` is the software completion loop. It waits until interrupts outpace processed completions, reads the hardware read index, walks queued `pt_cmd` entries until the software read index catches up, checks each descriptor for AE4-specific status errors, invokes the stored callback, updates queue accounting, and signals completions used for queue-full backpressure.
- `ae4_destroy_work()` cancels the delayed work and tears down ordered workqueues for all initialized queues.

## Dependencies
- PTDMA core types and dmaengine registration path.
- Device-managed IRQ registration and coherent DMA allocation.
- Ordered workqueues, waitqueues, completions, and atomics.

## Integration Points
- `ae4_core_init()` calls `pt_dmaengine_register()` and `ptdma_debugfs_setup()`, proving AE4 is implemented as a PTDMA-backed variant rather than a fully separate DMAengine stack.
- Command callbacks are supplied by `ptdma-dmaengine.c`.

## Risks
- `ae4_pending_work()` runs an infinite loop in a delayed-work context and relies on waitqueue sleep points rather than natural work termination.
- Queue accounting mixes hardware indexes, software counters, and command-list state; bugs here could stall completions or mis-handle queue-full logic.
- `max_hw_q` is user-configurable but hardware/IRQ provisioning must still match the real device.

## Test/Build Signals
- Runtime success is visible through queue workqueue creation, DMAengine registration, and debugfs setup.
- The file is always part of `ae4dma.o`; PCI transport is linked separately.
