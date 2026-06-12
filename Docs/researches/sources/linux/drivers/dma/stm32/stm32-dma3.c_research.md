# Research: sources/linux/drivers/dma/stm32/stm32-dma3.c

## Purpose
This file implements the newer STM32 DMA3 controller driver. Unlike the classic STM32 DMA driver, it programs a linked-list capable engine with per-channel FIFOs, optional CID/semaphore ownership control, wider bus widths, and native memcpy/slave/cyclic support.

## Important APIs/Data Structures
- `struct stm32_dma3_ddata` is the device-wide state: MMIO base, clock, channel count, request count, per-port maximum data widths, AXI burst limit, and an array of `struct stm32_dma3_chan`.
- `struct stm32_dma3_chan` tracks channel ID, IRQ, FIFO capabilities, semaphore/CID mode, DT and runtime configuration, the DMA pool for linked-list descriptors, current software descriptor, transfer-complete mode, and DMAEngine virtual channel state.
- `struct stm32_dma3_hwdesc` is the hardware linked-list item with packed `CTR1`, `CTR2`, `CBR1`, `CSAR`, `CDAR`, and `CLLR` fields.
- `struct stm32_dma3_swdesc` wraps a `virt_dma_desc`, the programmed `CCR`, cyclic flag, and an array of `struct stm32_dma3_lli` elements, each pairing a hardware descriptor pointer with its DMA address.
- Main execution APIs include `stm32_dma3_alloc_chan_resources()`, `stm32_dma3_free_chan_resources()`, `stm32_dma3_issue_pending()`, `stm32_dma3_pause()`, `stm32_dma3_resume()`, `stm32_dma3_terminate_all()`, `stm32_dma3_tx_status()`, and the prep/config/filter/of_xlate helpers.

## Control Flow
1. Probe path:
   `stm32_dma3_probe()` maps registers, enables the clock, resets the block, derives channel and request counts from DT or hardware config registers, parses port-width capabilities and FIFO sizes, applies the RIF/CID availability filter with `stm32_dma3_check_rif()`, registers the DMAEngine device, registers each available channel individually, requests per-channel IRQs, registers the OF DMA controller, and enables runtime PM.
2. Channel selection/config:
   `stm32_dma3_of_xlate()` validates the three-cell DMA spec, requests a matching channel using `dma_request_channel()` plus `stm32_dma3_filter_fn()`, and stores DT configuration in the channel. Runtime slave parameters arrive separately through `stm32_dma3_config()`.
3. Descriptor preparation:
   Prep routines allocate one `stm32_dma3_swdesc`, then allocate/fill one or more hardware descriptors from a DMA pool. Each LLI contains fully formed source/destination addresses, block sizes, transfer modes, and next-link pointers.
4. Start/issue path:
   `stm32_dma3_issue_pending()` starts work when the virtual queue is non-empty and no descriptor is active. `stm32_dma3_chan_start()` removes the next virt-dma descriptor, writes the first hardware descriptor into channel registers, clears stale flags, enables the channel, and marks status `DMA_IN_PROGRESS`.
5. Completion/error path:
   `stm32_dma3_chan_irq()` first checks the global masked-interrupt summary bit, then inspects channel status flags. Transfer-complete events trigger cyclic callbacks or one-shot completion/start-next behavior. User-setting, link-update, and data-transfer errors set `DMA_ERROR` and reset the channel.
6. Pause/resume/status path:
   `stm32_dma3_pause()` and `stm32_dma3_resume()` use channel suspend control rather than the classic STM32 DMA workaround flow. `stm32_dma3_tx_status()` computes residue by suspending for a snapshot when needed, reading `CLLR`, `CBR1`, `CDAR`, and FIFO fill level, locating the current LLI, and accounting for pack/unpack FIFO bytes.
7. Ownership path:
   In semaphore mode, `stm32_dma3_get_chan_sem()` and `stm32_dma3_put_chan_sem()` manage CID1 channel ownership, and system resume reacquires semaphores that were previously held.

## Dependencies
- Depends on DMAEngine core, `virt-dma`, DMA pools, OF DMA, clocks, resets, runtime PM, and extensive controller-specific hardware configuration registers.
- Uses device tree compatibility data (`st,stm32mp25-dma3`) to cap AXI burst length.
- Integrates with security/ownership hardware through SECCFGR, CCIDCFGR, and semaphore registers.

## Integration Points
- Exposes an OF DMA provider for DMA3 clients through `of_dma_controller_register()`.
- Uses DMAEngine’s generic channel request/filter path rather than fixed index lookup, because channel suitability depends on request line, FIFO size, `dma-channel-mask`, and ownership state.
- Supports memcpy, slave SG, and cyclic clients from one controller implementation.

## Risks
- The driver has a strong coupling to hardware ownership policy. Misconfigured CID filtering or semaphore mode can make channels appear free but unusable, so `stm32_dma3_check_rif()` is safety-critical.
- Residue reporting is sophisticated but invasive: it may suspend a live channel to get a stable snapshot, and warns when it cannot obtain a reliable one.
- FIFO packing/unpacking complicates residue semantics because bytes may be read from source but not yet committed to destination memory.
- Linked-list descriptors are DMA-pooled and hardware-visible; any mismatch in alignment or update-bit programming can cause `ULEF` or `USEF` errors.

## Test/Build Signals
- Probe logs the controller revision and fails fast if no usable channels remain after RIF/CID filtering.
- Runtime signals include successful semaphore acquisition, IRQ-driven completion, residue/in-flight byte reporting, and explicit error logs for user setting, update link, and data transfer faults.
- PM suspend blocks when any registered channel is still enabled, and PM resume explicitly restores semaphore ownership when necessary.
