# Research: sources/linux/drivers/dma/ep93xx_dma.c

## Purpose
This file is the full DMAEngine driver for the Cirrus Logic EP93xx DMA controller family. It supports both memory-to-peripheral (`M2P`) channels and memory-to-memory or peripheral-assisted (`M2M`) channels, and it compensates for limited hardware chaining by flattening software descriptor chains onto double-buffered hardware state.

## Important APIs/Data Structures
- `struct ep93xx_dma_desc` is the software transaction descriptor. It stores source/destination addresses, segment size, completion state, an async-tx descriptor, and a linked list of chained segments.
- `struct ep93xx_dma_chan` is the runtime channel object. It embeds `struct dma_chan`, MMIO base, IRQ, clock, tasklet, active/queue/free lists, runtime slave-programming values, and flags such as cyclic mode.
- `struct ep93xx_dma_engine` is the per-controller object. It embeds `struct dma_device` plus a table of hardware-method function pointers (`hw_setup`, `hw_submit`, `hw_interrupt`, `hw_shutdown`, `hw_synchronize`) that let one driver body serve both M2P and M2M variants.
- Descriptor and queue helpers such as `ep93xx_dma_set_active()`, `ep93xx_dma_get_active()`, `ep93xx_dma_advance_active()`, `ep93xx_dma_desc_get()`, `ep93xx_dma_desc_put()`, and `ep93xx_dma_advance_work()` define the software scheduling model.
- DMAEngine entry points include `ep93xx_dma_alloc_chan_resources()`, `ep93xx_dma_free_chan_resources()`, `ep93xx_dma_prep_dma_memcpy()`, `ep93xx_dma_prep_slave_sg()`, `ep93xx_dma_prep_dma_cyclic()`, `ep93xx_dma_tx_submit()`, `ep93xx_dma_issue_pending()`, `ep93xx_dma_terminate_all()`, and `ep93xx_dma_synchronize()`.

## Control Flow
Probe goes through `ep93xx_dma_of_probe()` and `ep93xx_dma_probe()`. The driver allocates an engine object sized for either 10 M2P channels or 2 M2M channels, maps one MMIO resource and one IRQ per channel, acquires per-channel clocks, initializes list heads/tasklets, fills the DMAEngine function table, selects the M2P or M2M hardware method set, registers the DMAEngine device, and finally registers an OF DMA controller translator.

Normal execution is queue driven:
1. A prep API allocates one or more `ep93xx_dma_desc` objects from the channel free list and fills them with software-chained segments.
2. `ep93xx_dma_tx_submit()` assigns a cookie and either starts the transfer immediately or appends the first descriptor to the pending queue.
3. `ep93xx_dma_advance_work()` moves the next pending transaction into the `active` list and calls the hardware-specific `hw_submit()`.
4. The IRQ handler calls either `m2p_hw_interrupt()` or `m2m_hw_interrupt()` to decide whether a transfer is done, needs another buffer refill, or is spurious.
5. Completed work is finalized in `ep93xx_dma_tasklet()`, which marks cookies complete, unmaps async descriptors, returns descriptors to the free list, invokes callbacks, and starts the next queued transaction.

The hardware-specific subflows differ:
- M2P uses buffer 0/1 programming (`M2P_MAXCNT*`, `M2P_BASE*`) plus STALL/NFB interrupts.
- M2M programs source/destination/buffer-count registers for each half-buffer and uses additional controller-state checks because DONE interrupts can arrive before the channel is actually idle.

## Dependencies
- DMAEngine core and helper header `"dmaengine.h"`.
- Clock, IRQ, platform, DT, and DMA mapping infrastructure from the standard Linux subsystems.
- OF DMA controller registration through `<linux/of_dma.h>`.
- Overflow checking via `<linux/overflow.h>` for safe sizing logic in prep paths.

## Integration Points
- Exposes two DT-compatible controllers: `"cirrus,ep9301-dma-m2p"` and `"cirrus,ep9301-dma-m2m"`.
- Integrates with DMAEngine clients via slave SG, cyclic, and memcpy operations.
- Uses per-channel clock names (`m2p%u` or `m2m%u`) and per-resource IRQ/MMIO indexing from platform resources.
- OF DMA xlate hooks (`ep93xx_m2p_dma_of_xlate()` and `ep93xx_m2m_dma_of_xlate()`) translate DT request parameters into channel filters and runtime channel configuration.

## Risks
- The software-flattened chaining model depends on careful invariants around `active`, `queue`, and `free_list`; bugs in list rotation or cookie semantics would corrupt transfer ordering.
- The M2M interrupt path explicitly works around unreliable hardware DONE signaling. Any future changes that simplify this logic risk reintroducing premature completion.
- `ep93xx_dma_terminate_all()` tears down and reinitializes hardware without invoking callbacks; client code must tolerate silent discard.
- M2P error reporting logs details but does not propagate an error result to upper layers, which limits recovery semantics.
- IDE-related M2M settings are explicitly marked untested.

## Test/Build Signals
- Build signals include successful DMAEngine and OF DMA controller registration for both M2P and M2M variants.
- Runtime signals include per-channel clock enablement, successful IRQ registration, working memcpy/slave/cyclic prep paths, and correct callback delivery from tasklets.
- The driver logs several warning/error cases that are useful as test signals: invalid direction/configuration, oversized segments or periods, descriptor exhaustion, spurious interrupts, and hardware transfer failures.
