# Research: sources/linux/drivers/dma/mv_xor_v2.c

## Purpose
This file implements a platform `dmaengine` driver for Marvell XOR v2 hardware. It exposes memory copy, XOR offload, and pure interrupt operations by building hardware descriptors in memory, submitting them to a hardware descriptor queue, and completing them from an interrupt-driven tasklet path.

## Important APIs and Data Structures
- `struct mv_xor_v2_descriptor`: hardware descriptor format with operation mode, buffer size, source/destination fields, and packed data-buffer addressing for XOR inputs.
- `struct mv_xor_v2_sw_desc`: software wrapper holding a `dma_async_tx_descriptor`, an embedded hardware descriptor image, and membership in the free list.
- `struct mv_xor_v2_device`: controller state including clocks, MMIO bases, coherent descriptor queue memory, software descriptor array, one exposed `dma_chan`, pending-count bookkeeping, and an IRQ tasklet.
- `mv_xor_v2_prep_dma_memcpy()`, `mv_xor_v2_prep_dma_xor()`, `mv_xor_v2_prep_dma_interrupt()`: populate software descriptors for supported operations.
- `mv_xor_v2_tx_submit()`: assigns a DMA cookie, copies the software-built hardware descriptor into the coherent hardware queue, and increments the pending counters.
- `mv_xor_v2_issue_pending()`: notifies hardware about queued descriptors with `MV_XOR_V2_DMA_DESQ_ADD_OFF`.
- `mv_xor_v2_interrupt_handler()` and `mv_xor_v2_tasklet()`: interrupt top half only detects work; tasklet drains completed descriptors, completes cookies, invokes callbacks, and returns software descriptors to the free list.
- `mv_xor_v2_probe()`: maps resources, enables clocks, allocates MSI, allocates coherent descriptor queue memory, initializes all software descriptors, configures the `dma_device`, and registers it.

## Control Flow
- Probe allocates a single controller instance, maps DMA/global register spaces, enables clocks, allocates one MSI interrupt, selects 128-byte descriptor mode, allocates a coherent hardware queue of `MV_XOR_V2_DESC_NUM` entries, and seeds a free list of software descriptors.
- Clients prepare work through `device_prep_dma_memcpy`, `device_prep_dma_xor`, or `device_prep_dma_interrupt`. Each path pulls an acknowledged descriptor from `free_sw_desc`, fills operation-specific fields, and returns the async descriptor.
- `tx_submit` copies the prepared hardware descriptor into the coherent queue at `hw_queue_idx`, advances the index modulo `MV_XOR_V2_DESC_NUM`, and tracks the number of descriptors waiting to be issued.
- `issue_pending` writes the number of pending descriptors to hardware, which starts queue processing.
- The IRQ handler reads `MV_XOR_V2_DMA_DESQ_DONE_OFF`; if the pending-completion count is nonzero it schedules the tasklet.
- The tasklet rereads the completion register, uses the descriptor ID embedded in each hardware descriptor to recover the software descriptor, completes cookies and callbacks, runs dependencies, returns descriptors to the free list, and finally writes the deallocation count back to hardware.
- Suspend stops the descriptor queue; resume reapplies descriptor size, interrupt-message thresholds, and queue initialization.

## Dependencies
- Linux DMAEngine core via `"dmaengine.h"` and async-tx helpers.
- Platform-device, MSI, clock, DMA mapping, MMIO, tasklet, and OF support.
- Coherent DMA memory for the hardware descriptor queue.
- Device tree match table with compatible string `"marvell,xor-v2"`.

## Integration Points
- Registers one `dma_device` with capabilities `DMA_MEMCPY`, `DMA_XOR`, and `DMA_INTERRUPT`.
- Exposes a single DMA channel through `dma_dev->channels`.
- Uses MSI setup callback `mv_xor_v2_set_msi_msg()` to program hardware interrupt-message registers.
- Relies on dmaengine callback helpers such as `dma_cookie_assign`, `dma_cookie_complete`, `dmaengine_desc_get_callback_invoke`, and `dma_run_dependencies`.
- Consumes platform resources 0 and 1 as DMA and global register blocks.

## Risks
- Descriptor reuse depends on `async_tx_test_ack()`; callers that do not ack descriptors can starve the free list.
- Queue management assumes the tasklet keeps pace with completions; there is no explicit overflow protection beyond the fixed descriptor count.
- The tasklet uses the descriptor ID stored in hardware memory, so corruption of the descriptor queue can map completions to the wrong software object.
- The probe path sets cache/shareability attributes as a temporary SMMU-less solution; the comment indicates this is not the final coherency design.
- Only one channel is exposed, so concurrency is serialized through one queue and one software free list.

## Test/Build Signals
- Compile-time sanity check: `BUILD_BUG_ON(sizeof(struct mv_xor_v2_descriptor) != MV_XOR_V2_EXT_DESC_SIZE)`.
- Driver registration path is `module_platform_driver(mv_xor_v2_driver)`.
- Successful initialization logs `Marvell Version 2 XOR driver`.
- PM hooks exist through `.suspend` and `.resume`, which are signals that suspend/resume behavior is expected to compile and link.
