# Research: sources/linux/drivers/dma/nbpfaxi.c

## Purpose
This file implements a Renesas NBPFAXI64 DMAEngine driver supporting memory-to-memory copies and slave transfers. It separates hardware-facing linked-descriptor programming from generic descriptor lifecycle management, with per-channel queues, tasklets, and explicit error handling.

## Important APIs and Data Structures
- `struct nbpf_link_reg`: packed hardware link descriptor written to DMA-visible memory.
- `struct nbpf_link_desc`: software wrapper tying one hardware link descriptor to a parent transfer descriptor.
- `struct nbpf_desc`: user-visible transfer descriptor with `dma_async_tx_descriptor`, total length, channel ownership, SG list of link descriptors, and queue-list node.
- `struct nbpf_channel`: per-channel state containing a `dma_chan`, tasklet, register base, slave configuration data, DT terminal/request flags, descriptor free/queued/active/done lists, current running descriptor, and pause state.
- `struct nbpf_device`: controller state with registered `dma_device`, MMIO base, optional burst tuning values, clock, config model, error IRQ, and variable-length channel array.
- `nbpf_prep_memcpy()` and `nbpf_prep_slave_sg()`: build descriptors through the shared `nbpf_prep_sg()` path.
- `nbpf_issue_pending()`: moves queued descriptors to active and starts the first idle transfer.
- `nbpf_chan_irq()` and `nbpf_err_irq()`: handle normal completion and controller-wide error signaling.
- `nbpf_desc_page_alloc()`: bulk-allocates pages containing both software descriptors and DMA-mapped hardware link descriptors.

## Control Flow
- Probe uses OF match data to select the controller model, maps registers, reads optional max-burst properties, collects IRQ resources under three supported layouts, requests the error IRQ, creates each DMA channel, enables the clock, configures controller-global interrupt behavior, registers the DMA engine, and registers an OF DMA translator.
- Channel resource allocation initializes all descriptor lists, allocates an initial descriptor page, and writes the default link-mode/request configuration into channel registers.
- Preparation first obtains a transfer descriptor from the free pool, allocating additional descriptor pages if needed. Each SG element consumes a `nbpf_link_desc` whose hardware image is filled by `nbpf_prep_one()` according to transfer direction, slave width/burst settings, DT-configured DMA request polarity/level, and whether the segment is terminal.
- `tx_submit` assigns a cookie and appends the descriptor to the queued list.
- `issue_pending` splices queued descriptors onto the active list and, if the channel is idle, programs `NBPF_CHAN_NXLA` and enables the channel via `nbpf_start()`.
- On normal IRQ, `nbpf_chan_irq()` acknowledges completion, moves the running descriptor to the done list, starts the next active descriptor if present, and schedules the channel tasklet.
- The tasklet completes cookies, invokes callbacks, retains descriptors until user ACK when necessary, and recycles both transfer descriptors and link descriptors back to their free pools.
- Error IRQ handling loops across all reported error bits, aborts affected channels with reset/timeout logic, and force-idles all pending work without callbacks.
- Freeing channel resources halts the channel, idles all queues, resets default channel configuration, unmaps all hardware link descriptors, and frees backing pages.

## Dependencies
- Linux DMAEngine core, platform bus, OF DMA helpers, coherent/streaming DMA mapping, tasklets, clock framework, and DT bindings from `dt-bindings/dma/nbpfaxi.h`.
- Device tree for model selection, optional burst tuning, and DMA request-line configuration.
- Shared IRQ support, since both channel and error handlers request IRQs with `IRQF_SHARED`.

## Integration Points
- Registers `DMA_MEMCPY`, `DMA_SLAVE`, and `DMA_PRIVATE` capabilities.
- Uses `of_dma_controller_register()` with a two-cell translator: terminal ID and request-line flags.
- Supports client `device_config`, `device_pause`, `device_terminate_all`, `device_issue_pending`, `device_tx_status`, `device_prep_dma_memcpy`, and `device_prep_slave_sg`.
- The slave configuration path caches source/destination addresses and derived transfer widths/bursts for later descriptor construction.
- Runtime PM hooks only gate the controller clock.

## Risks
- Descriptor management is list-heavy and lock-sensitive; incorrect list movement would leak link descriptors or mis-sequence completions.
- Error handling explicitly aborts queued transfers without callbacks, which may surprise clients that assume callback-on-failure semantics.
- `nbpf_prep_one()` contains special behavior for device-to-memory unreliability and unknown-length receivers; slave-driver assumptions about widths and bursts matter to correctness.
- Descriptor-page allocation maps many individual hardware descriptors with streaming DMA API; partial mapping failure requires careful unwind and is a maintenance hotspot.
- Pause is implemented by suspend plus channel disable, matching the comment that reception of unknown lengths is a special case; resume semantics depend on clients reissuing work correctly.

## Test/Build Signals
- `BUILD_BUG_ON(sizeof(struct nbpf_desc_page) > PAGE_SIZE)` enforces the page-packing design at build time.
- The probe path rejects unsupported IRQ topologies, so boot logs around `-ENXIO` or `-EINVAL` are meaningful hardware-description signals.
- Runtime PM ops exist and only toggle the clock, which is a clue for suspend/resume smoke tests.
- Registration uses `module_platform_driver(nbpf_driver)` and both OF and platform ID tables are present, so either enumeration style is expected to compile.
