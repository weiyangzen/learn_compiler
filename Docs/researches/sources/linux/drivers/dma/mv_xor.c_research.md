# Research: sources/linux/drivers/dma/mv_xor.c

## Purpose
This file implements the Marvell XOR offload engine as a dmaengine provider for XOR, memcpy, and interrupt operations. It manages software descriptor slots backed by a write-combined hardware descriptor pool, programs descriptor or register mode depending on hardware generation, and includes built-in self-tests during channel bring-up.

## Important APIs/data structures
- `struct mv_xor_device` and `struct mv_xor_chan` from `mv_xor.h`: controller/channel state, MMIO bases, descriptor pools, tasklet, channel lists, dummy buffers, and cached suspend registers.
- `struct mv_xor_desc_slot`: software slot carrying list links, operation type, pointer to hardware descriptor memory, and async descriptor.
- `struct mv_xor_desc`: hardware descriptor format with destination, source array, byte count, and command/status fields.
- Descriptor helpers: `mv_desc_init`, `mv_desc_set_mode`, `mv_desc_set_next_desc`, `mv_desc_set_src_addr`.
- Channel helpers: `mv_chan_start_new_chain`, `mv_chan_slot_cleanup`, `mv_xor_issue_pending`, `mv_xor_interrupt_handler`, `mv_chan_memcpy_self_test`, `mv_chan_xor_self_test`.

## Control flow
- Probe maps low/high MMIO windows, determines the XOR hardware type from DT or platform data, programs MBUS windows, optionally enables a clock, limits the number of exposed engines/channels based on CPU count, and adds channels either from DT child nodes or platform data.
- `mv_xor_channel_add()` allocates channel state, maps dummy buffers for interrupt emulation, allocates a write-combined descriptor pool, configures dmaengine capabilities and prep callbacks from the capability mask, clears errors, requests the IRQ, unmasks interrupts, selects descriptor or register mode, initializes lists and cookies, runs memcpy and XOR self-tests when supported, and registers the per-channel dmaengine device.
- Prep operations:
  - `mv_xor_prep_dma_xor()` validates transfer size, adds IO windows for all involved addresses, allocates a descriptor slot, initializes the hardware descriptor, and sets each source address.
  - `mv_xor_prep_dma_memcpy()` is a one-source XOR wrapper.
  - `mv_xor_prep_dma_interrupt()` uses dummy buffers to encode an interrupt as a minimum-sized XOR/memcpy-style transaction.
- Submission and execution use the slot lists:
  - descriptors are allocated from `free_slots`
  - submission chains them on `chain`
  - `mv_chan_start_new_chain()` writes the hardware next-descriptor pointer and increments `pending`
  - `mv_xor_issue_pending()` activates the hardware once `pending >= MV_XOR_THRESHOLD`
- IRQ top half checks for errors, schedules the tasklet, and clears end-of-chain causes.
- `mv_xor_tasklet()` calls `mv_chan_slot_cleanup()`, which inspects hardware descriptor status, completes finished cookies, unmaps DMA mappings, runs callbacks and dependencies, moves descriptors to completed/free lists based on ACK state, and kicks the next waiting chain if the engine is idle.
- Remove unregisters the per-channel dmaengine device, frees descriptor pool and dummy mappings, drops channels from the list, and frees IRQs.
- Suspend stores per-channel config/mask registers; resume restores them and reprograms MBUS windows.

## Dependencies
- Linux dmaengine and async-tx infrastructure.
- Platform data support and device tree matches for Orion, Armada 38x, and Armada 37xx.
- Marvell MBUS window helpers and optional clock support.
- Interrupt and tasklet bottom-half processing.

## Integration points
- Provides capabilities based on platform/DT channel masks, potentially including `DMA_XOR`, `DMA_MEMCPY`, and `DMA_INTERRUPT`.
- Self-registers one dmaengine device per hardware channel rather than one controller-wide device.
- Uses MBUS window programming so DMA addresses outside preconfigured DRAM windows can still be targeted.
- Platform driver supports suspend/resume and is built in via `builtin_platform_driver`.

## Risks
- The driver uses built-in self-tests during probe; any mapping, timing, or window-programming issue disables the channel entirely.
- IO-window management is dynamic and bounded by `WINDOW_COUNT`; workloads touching many disjoint address ranges can exhaust windows.
- Descriptor cleanup relies on hardware status polling in tasklets and careful ACK semantics; mistakes can leak slots or complete work out of order.
- Error interrupts are mostly fatal diagnostics: non-decode errors dump registers and trigger `WARN_ON(1)`.
- Probe tracks a static `mv_xor_engine_count`, but the shown code never increments it, so the intended engine-limiting policy may be incomplete or ineffective in this file alone.

## Test/build signals
- Strong runtime signals are the built-in memcpy and XOR self-tests, which gate channel registration.
- Good tests include:
  - XOR correctness across multiple sources
  - memcpy throughput and completion ordering
  - interrupt-only operation via dummy buffers
  - suspend/resume register restoration
  - MBUS window pressure from varying DMA addresses
