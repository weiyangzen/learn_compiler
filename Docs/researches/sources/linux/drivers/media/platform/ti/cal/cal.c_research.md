# Research: sources/linux/drivers/media/platform/ti/cal/cal.c

## Purpose
This file is the core TI CAL platform driver. It defines supported formats and SoC data, manages CAL/CAMERARX hardware contexts, handles DMA interrupts, binds external camera subdevices through V4L2 async notifiers, registers media/V4L2 devices, and implements platform probe/remove plus runtime PM.

## Important APIs/Data Structures
Key data structures come from `cal.h`: `struct cal_dev`, `struct cal_ctx`, `struct cal_camerarx`, `struct cal_dmaqueue`, `struct cal_data`, and `struct cal_format_info`. The global `cal_formats[]` table maps V4L2 fourcc values to media-bus codes and bits per pixel. SoC-specific `struct cal_data` instances describe CAMERARX bitfields, lane counts, PHY count, and quirks for DRA72x, DRA76x, and AM654-compatible devices. IRQ handling uses the DMA state machine `CAL_DMA_RUNNING`, `CAL_DMA_STOP_REQUESTED`, `CAL_DMA_STOP_PENDING`, and `CAL_DMA_STOPPED`.

## Control Flow
Probe selects SoC data from the OF match table, maps registers, initializes CAMERARX regmaps and PHY subdevices, reads hardware information, initializes media/V4L2 core state, creates CAL contexts, requests the IRQ, enables runtime PM, and registers media-facing devices. Async notifier binding links external source subdevices into CAMERARX sink pads and stores the source pad. Notifier completion registers the video contexts and, in MC mode, subdevice nodes.

Streaming control is split between `cal-video.c` and this file. `cal_ctx_prepare()` derives CSI-2 virtual channel and datatype from frame descriptors when available, reserves a pixel processor for video capture, and records whether pixel processing is needed. `cal_ctx_start()` resets per-VC sequence accounting when first used, programs CSI-2 context registers, pixel processing, write DMA registers, enables DMA start/end interrupts, and enables write DMA. `cal_ctx_stop()` requests a graceful stop, waits up to 500 ms for the IRQ path to mark DMA stopped, then disables IRQs, CSI-2 context, and pixel processor.

The top-level IRQ reads and clears three CAL IRQ status banks. It reports OCPO, complex I/O, and virtual-channel errors, then dispatches WDMA start/end events per context. Start events queue the next buffer address or transition a stop request into stop-pending. End events complete the old active buffer if a pending buffer took over and wake stop waiters when DMA has stopped.

## Dependencies
This file depends on Linux platform-device, OF, clocks, interrupts, runtime PM, regmap/syscon, V4L2 async/media APIs, and videobuf2 DMA-contig. It directly uses the register definitions from `cal_regs.h` and the CAMERARX helpers declared in `cal.h` but implemented outside this listed set.

## Integration Points
Exports used by `cal-video.c` include `cal_format_by_fourcc()`, `cal_format_by_code()`, `cal_ctx_prepare()`, `cal_ctx_unprepare()`, `cal_ctx_set_dma_addr()`, `cal_ctx_start()`, `cal_ctx_stop()`, `cal_ctx_v4l2_init()`, `cal_ctx_v4l2_register()`, and cleanup/unregister functions. The async notifier integrates board/device-tree camera endpoints with CAL media entities. Runtime PM gates register access during streaming.

## Risks
The WDMA IRQ ordering is explicitly racy when start and end arrive together, and the handler uses frame height to choose the most likely ordering. DMA shutdown depends on IRQ completion and falls back after a timeout, so missed interrupts can lead to forced disable and errored buffers. Pixel processor reservation is limited to four slots and shared across contexts. Frame descriptor handling supports exactly one entry; multi-entry streams return `-EINVAL`.

## Test/Build Signals
Build signals include successful compilation against V4L2 async notifier, media controller, regmap, and runtime PM APIs. Runtime signals include device probe, hardware revision logs, media device registration, async subdevice binding, video node registration, clean stream start/stop, sequence increments, and absence of rate-limited CIO/VC/OCPO error logs during capture.
