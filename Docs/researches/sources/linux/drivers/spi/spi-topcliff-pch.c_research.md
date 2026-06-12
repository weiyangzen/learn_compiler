# Research: sources/linux/drivers/spi/spi-topcliff-pch.c

## Purpose
This file implements the SPI host driver for Intel EG20T Topcliff PCH and LAPIS/ROHM ML7213, ML7223, and ML7831 IOH devices. It binds as a PCI driver, creates one or more child platform devices for hardware SPI channels, and registers each channel as a Linux SPI controller with optional DMA acceleration.

## Important APIs/Data Structures
`struct pch_spi_data` is the per-channel state: mapped register base, controller pointer, work item, wait queue, software message queue, active transfer indices, temporary packet buffers, current SPI device/message/transfer, DMA state, and suspend/remove flags. `struct pch_spi_dma_ctrl` tracks the PCH DMA device, TX/RX channels, coherent buffers, scatterlists, and submitted descriptors. `struct pch_spi_board_data` and `struct pch_pd_dev_save` bridge the PCI parent to the per-channel platform devices.

Important callbacks include `pch_spi_transfer()` for queuing messages, `pch_spi_process_messages()` for worker-context transfer execution, `pch_spi_handler()` for FIFO interrupt handling, `pch_dma_rx_complete()` for DMA completion, `pch_spi_pd_probe()`/`pch_spi_pd_remove()` for platform-channel lifetime, and `pch_spi_probe()`/`pch_spi_remove()` for PCI lifetime.

## Control Flow
PCI probe allocates board metadata, requests PCI regions, enables the device, and creates a `pch-spi` platform device for each channel described by the PCI ID table. Platform probe allocates a `spi_controller`, maps the per-channel register window, initializes the queue/work/wait structures, resets the hardware, requests the shared PCI IRQ, optionally allocates coherent DMA buffers, and registers the controller.

SPI messages enter through the legacy controller `transfer` callback. `pch_spi_transfer()` rejects requests during suspend/removal, enqueues the message on `data->queue`, and schedules `pch_spi_process_messages()`. The worker selects/configures the chip, then iterates message transfers. In PIO mode it allocates 16-bit staging buffers, loads up to the FIFO depth, enables interrupts, waits for `transfer_complete`, copies received words back to the caller, and frees staging memory. In DMA mode it requests PCH DMA channels, slices transfers into `PCH_BUF_SIZE` chunks, builds RX/TX scatterlists around coherent buffers, starts both DMA descriptors, enables SPI, waits for RX completion, copies RX data back, and releases channels after the message.

The interrupt path clears status, reports overrun errors, services readable FIFO entries in PIO mode, writes more TX words as RX drains, disables receive interrupts near the final FIFO-sized tail, and wakes the worker when final transfer status indicates completion. PM handling marks the PCI board suspended, frees/reacquires per-channel IRQs across platform suspend/resume, and blocks new queued transfers while suspended.

## Dependencies
The driver depends on PCI enumeration, platform-device child registration, Linux SPI core legacy message callbacks, IRQ handling, workqueues, wait queues, MMIO accessors, DMAEngine, PCH DMA channel filtering via `<linux/pch_dma.h>`, coherent DMA allocation, and optional module parameter configuration through `use_dma`.

## Integration Points
Supported PCI IDs are declared in `pch_spi_pcidev_id`; the PCI driver is named `pch_spi`, and the channel platform driver is named `pch-spi`. The registered SPI controllers expose up to `PCH_MAX_CS` chip selects, 8- and 16-bit words, CPOL/CPHA/LSB-first mode bits, forced RX/TX dummy handling, and a 5 MHz maximum speed. The `use_dma` module parameter controls whether newly probed channels attempt DMA operation.

## Risks
The driver maintains its own message queue and completion callbacks instead of using modern `transfer_one` flow, so races around suspend, removal, and callback execution are subtle. DMA channel requests happen per message, and several error paths in scatterlist/descriptor setup return without fully unwinding earlier allocations. Transfer code mutates `cur_trans->len` and temporarily advances `cur_trans->rx_buf` in DMA mode, then restores only selected fields. PIO staging buffers are allocated per transfer and the queue-flush path inside `pch_spi_set_tx()` can complete queued messages while the worker is mid-processing. The code shares one PCI IRQ across channels, so correct status filtering and suspend state are important.

## Test/Build Signals
Build coverage needs PCI, platform bus, SPI core, DMAEngine, and PCH DMA support. Runtime signals include successful PCI region request and child platform registration, `pch-spi` controller registration per channel, IRQ request success, optional "Use DMA for data transfers" logging, successful 8- and 16-bit loopback/flash transfers in PIO and DMA modes, clean suspend/resume with IRQ re-registration, and no wait-event timeout or overrun logs during long transfers.
