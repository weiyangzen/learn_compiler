# Research: sources/linux/drivers/dma/sun4i-dma.c

## Purpose
This driver exposes the Allwinner sun4i/suniv DMA controller through Linux DMAengine. It supports memory copy, slave scatter-gather, and cyclic audio-style workloads across two hardware classes: normal DMA channels and dedicated DMA channels. Because the hardware lacks linked-list DMA, the driver emulates SG and cyclic sequencing in software using virtual descriptors made of smaller “promises”.

## Important APIs and Data Structures
`struct sun4i_dma_dev` owns the controller state: MMIO base, IRQ, clock/reset handles, a channel-usage bitmap, the `dma_device`, and arrays of physical channels (`pchans`) and virtual channels (`vchans`). The matched `struct sun4i_dma_config` abstracts SoC differences such as channel counts, DRQ numbering, bus-width bit placement, burst conversion rules, and reset presence.

`struct sun4i_dma_pchan` models a hardware execution slot. Each pchan has a base register window, a pointer to the currently assigned virtual channel, and a flag indicating whether it is a dedicated DMA channel.

`struct sun4i_dma_vchan` is the client-visible virtual channel. It embeds `virt_dma_chan`, stores the requested endpoint and slave config, and tracks the current physical channel, the in-flight `promise`, and the owning `contract`.

`struct sun4i_dma_contract` is the driver’s software descriptor abstraction. It embeds `virt_dma_desc` and contains two lists: `demands` for promises not yet run and `completed_demands` for finished ones. Flags mark cyclic transfers and whether half-transfer interrupts should be used.

`struct sun4i_dma_promise` is the unit actually programmed into hardware: register-ready `cfg`, optional `para`, source address, destination address, and byte count.

Core DMAengine entry points are `sun4i_dma_prep_dma_memcpy()`, `sun4i_dma_prep_slave_sg()`, `sun4i_dma_prep_dma_cyclic()`, `sun4i_dma_issue_pending()`, `sun4i_dma_tx_status()`, `sun4i_dma_terminate_all()`, and `sun4i_dma_config()`.

## Control Flow
Probe in `sun4i_dma_probe()` selects SoC-specific limits from the match table, maps registers, enables clocks, optionally deasserts reset, allocates pchan/vchan arrays, initializes every `virt_dma_chan`, disables leftover bootloader IRQ state, requests the controller IRQ, registers the DMAengine device, and exposes the OF translation hook.

Preparation is fundamentally software-queued. `generate_dma_contract()` creates an empty descriptor. Each prep routine then fills it with one or more `promise` nodes:
- `sun4i_dma_prep_dma_memcpy()` creates a single SDRAM-to-SDRAM promise and chooses maximum burst/4-byte width for throughput.
- `sun4i_dma_prep_slave_sg()` creates one promise per SG element, choosing endpoint DRQ type and IO-vs-linear address modes based on direction and channel type.
- `sun4i_dma_prep_dma_cyclic()` creates a loopable sequence of promises. For transfers that can safely combine two periods into one hardware programming window, it doubles `period_len` and enables half-transfer interrupts to cut reprogramming frequency in half.

Execution starts from `sun4i_dma_issue_pending()`, which calls `__execute_vchan_pending()` under the vchan lock. That helper tries to reserve a suitable physical channel with `find_and_use_pchan()`, rejects dispatch if the virtual endpoint already has an in-flight promise, removes empty completed contracts, selects the first pending promise from the next contract, enables the relevant interrupts, and writes addresses/count/config into the normal or dedicated register layout with `configure_pchan()`.

Interrupt handling is centralized in `sun4i_dma_interrupt()`. It reads the pending bitmap, maps each set bit back to a pchan and vchan, and distinguishes half-transfer events from end-transfer events. End events move the current promise from `demands` to `completed_demands`. For cyclic contracts, the handler immediately picks the next promise with `get_next_cyclic_promise()`, reprograms the same pchan, and calls `vchan_cyclic_callback()`. For non-cyclic work, it frees the physical channel, disables the handled IRQ source, and then scans all virtual channels to dispatch newly unblocked work.

Termination is blunt but simple. `sun4i_dma_terminate_all()` clears the hardware configuration register to stop the pchan, disables interrupts, releases the physical channel, resets per-vchan processing pointers, and frees all queued descriptors via virt-dma.

## Dependencies
The file depends on generic kernel DMAengine and `virt-dma.h`, plus common platform-driver facilities such as clocks, resets, IRQs, OF DMA registration, and DMA mapping types. It uses bitmap helpers to track physical-channel allocation and list primitives to maintain software descriptor queues.

The only non-generic dependency is the per-SoC configuration table in this file, which captures differing register encodings and hardware limits for sun4i and suniv variants.

## Integration Points
Device tree clients obtain channels via `sun4i_dma_of_xlate()`, which expects a two-cell specifier: `is_dedicated` and `endpoint`. That choice is written into the selected virtual channel before the client uses normal DMAengine APIs.

Peripheral drivers integrate through `dma_slave_config`, especially burst and width fields consumed by `generate_ndma_promise()` and `generate_ddma_promise()`. The driver also exposes `DMA_MEMCPY` and `DMA_CYCLIC`, so memcopy users and audio-style cyclic users share the same controller backend.

The driver’s SoC integration hinges on the match data table. Different compatibles swap burst encoders, DRQ limits, bus-width field positions, and reset handling without changing the higher-level control flow.

## Risks
Because the hardware has no native linked-list execution, correctness depends on software interrupt latency and sequencing. Heavy interrupt delay can increase service latency, especially for cyclic transfers that rely on prompt pchan reprogramming.

The prep paths have partial cleanup gaps. Several failure branches in `sun4i_dma_prep_slave_sg()` and `sun4i_dma_prep_dma_cyclic()` still carry `TODO` comments instead of freeing all previously allocated promises, so repeated allocation failures could leak memory until descriptor teardown.

Endpoint exclusivity is enforced in software through `vchan->processing`. If a client or future maintenance change weakens that invariant, the controller could interleave incompatible operations for the same endpoint.

There is also a hardware-specific tuning risk in dedicated DMA mode: `SUN4I_DDMA_MAGIC_SPI_PARAMETERS` is explicitly described as experimentally derived. That makes timing behavior correct for known users but potentially fragile for untested peripherals.

Residue reporting is best-effort. `sun4i_dma_tx_status()` sums queued promises and then substitutes the current hardware byte-count register for the first demand when possible, so the precision depends on the queue state and current pchan ownership.

## Test and Build Signals
Successful build requires the generic DMAengine/virt-dma stack plus Allwinner platform, clock, reset, and OF support. At runtime, good probe signals are successful clock enable, IRQ request, `dmaenginem_async_device_register()`, and `of_dma_controller_register()`.

Useful behavioral signals visible from the code are:
- memcopy path accepts only the widths and bursts that `convert_burst_*()` and `convert_buswidth()` can encode
- cyclic mode should generate `vchan_cyclic_callback()` on half or end interrupts depending on contract layout
- non-cyclic work should free a pchan on completion and allow the interrupt handler’s rescan loop to dispatch the next waiting vchan
- termination should leave `processing` and `pchan` cleared so the channel can be reused

The file contains targeted `dev_dbg()` messages around dispatch and completion, but no dedicated self-test hooks; practical validation is controller registration plus workload-specific transfer completion.
