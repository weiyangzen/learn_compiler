# Research: sources/linux/drivers/dma/stm32/stm32-dma.c

## Purpose
This file implements the classic STM32 DMA controller driver using the DMAEngine virtual-channel framework. It supports slave transfers, cyclic audio-style transfers, and optional memcpy mode on SoCs that expose memory-to-memory capability.

## Important APIs/Data Structures
- `struct stm32_dma_device` owns the MMIO base, clock, mem2mem capability flag, and eight `struct stm32_dma_chan` objects.
- `struct stm32_dma_chan` tracks a virtual DMA channel’s configuration, current descriptor, next scatter-gather index, runtime status, saved register state for pause/resume, FIFO threshold/burst policy, and optional MDMA trigger metadata.
- `struct stm32_dma_desc` holds one DMA transaction as a `virt_dma_desc` plus an array of `struct stm32_dma_sg_req`, each of which snapshots the exact register programming for one SG segment or period.
- Core control APIs include `stm32_dma_alloc_chan_resources()`, `stm32_dma_free_chan_resources()`, `stm32_dma_issue_pending()`, `stm32_dma_pause()`, `stm32_dma_resume()`, `stm32_dma_terminate_all()`, `stm32_dma_tx_status()`, and the various prep/config functions.
- Interrupt handling centers on `stm32_dma_chan_irq()`, `stm32_dma_handle_chan_done()`, and `stm32_dma_start_transfer()`.

## Control Flow
1. Probe path:
   `stm32_dma_probe()` allocates device state, maps registers, enables and optionally resets the block, initializes the DMAEngine capability mask, sets per-channel IRQ metadata, registers the DMA engine, requests one IRQ per stream, registers OF translation, and enables runtime PM.
2. Channel configuration:
   OF clients use `stm32_dma_of_xlate()` to request a specific stream and request line. That function validates the four-cell spec, acquires the virtual channel, and stores static per-stream configuration through `stm32_dma_set_config()`. Runtime peripheral addresses and widths arrive later through `stm32_dma_slave_config()`.
3. Descriptor preparation:
   The prep functions build `struct stm32_dma_desc` instances whose `sg_req[]` entries contain precomputed register images per SG item or cyclic period. This allows the start path to program hardware without recomputing layout decisions.
4. Start/issue path:
   `stm32_dma_issue_pending()` asks virt-dma whether work is pending and, if the channel is idle, calls `stm32_dma_start_transfer()`. That routine dequeues the next descriptor, writes the stream registers, clears stale IRQ flags, optionally preconfigures the next cyclic buffer, enables the stream, and marks status `DMA_IN_PROGRESS`.
5. Completion path:
   `stm32_dma_chan_irq()` reads status flags, clears FEI/DMEI/TCI/HTI as needed, logs errors, and calls `stm32_dma_handle_chan_done()` when transfer-complete interrupts are enabled. For cyclic transfers it invokes `vchan_cyclic_callback()` and rotates the SG index or performs pause/resume reconfiguration. For one-shot transfers it completes the cookie, clears `chan->desc`, and starts the next queued transfer.
6. Pause/resume path:
   `stm32_dma_pause()` disables the stream and snapshots `SCR`/`NDTR`, plus current addresses when needed. `stm32_dma_resume()` reconstructs the current position, fixes address pointers and NDTR, temporarily suppresses CIRC/DBM where required, and re-enables the stream from the stopped point.
7. Status/residue path:
   `stm32_dma_tx_status()` computes residue through `stm32_dma_desc_residue()`, which cross-checks current hardware buffer selection in double-buffer mode to avoid races with automatic hardware reload.

## Dependencies
- Depends on DMAEngine core, `virt-dma`, clocks, resets, OF DMA, runtime PM, and standard Linux MMIO helpers.
- Interacts with optional STM32 MDMA triggering through `stm32_dma_mdma_config` fields embedded per channel.
- Uses DT properties such as `st,mem2mem`.

## Integration Points
- Registers a DMAEngine provider for OF clients through `of_dma_controller_register()`.
- Integrates with DMAMUX by accepting transformed OF DMA arguments that include request-line and stream config values.
- Supports higher-level DMA clients that need slave SG, cyclic, or memcpy transactions.

## Risks
- Pause/resume logic is intentionally intricate because classic STM32 DMA CIRC/DBM autoreload semantics make mid-transfer restart nontrivial; regressions here would show up as repeated or skipped audio/network buffers.
- Residue calculation in cyclic/double-buffer mode explicitly documents a race against hardware buffer switching. The driver approximates when it detects the race, so residue is not perfectly exact in all cases.
- Error handling mostly logs and clears status. For some failures the hardware may have disabled the channel before software reacts.
- The per-segment register snapshot design is robust, but it increases dependence on prep-time correctness: a bad `sg_req` image is replayed directly into hardware.

## Test/Build Signals
- Probe success is visible through DMA engine registration and per-channel IRQ request success.
- Runtime signals include correct cyclic callbacks, accurate pause/resume recovery, residue reporting, and IRQ diagnostics such as FIFO or direct-mode errors.
- PM suspend refuses to proceed if any stream remains enabled, which is a clear runtime guard for active-transfer safety.
