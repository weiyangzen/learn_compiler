# Research: sources/linux/drivers/media/pci/netup_unidvb/netup_unidvb_core.c

## Purpose
This is the main PCI driver for the NetUP Universal Dual DVB-CI card. It owns PCI probing/removal, MMIO mapping, coherent DMA allocation, DVB frontend registration, videobuf2 capture queues, shared interrupt dispatch, CI setup, I2C registration, and optional SPI flash exposure for firmware updates.

## Important APIs/Data Structures
- `netup_unidvb_initdev()` and `netup_unidvb_finidev()` are the PCI probe/remove entry points.
- `netup_unidvb_isr()` dispatches shared interrupts to SPI, I2C, DMA, and CI handlers.
- `struct netup_dma_regs` describes each hardware DMA engine's control, ring base, size, timeout, current address, and counters.
- `struct netup_unidvb_buffer` wraps `vb2_v4l2_buffer` for queued TS output to DVB consumers.
- `netup_unidvb_dvb_init()`, `netup_unidvb_dma_init()`, and `netup_unidvb_ci_setup()` initialize the major device subsystems.

## Control Flow
Probe requests frontend modules, detects hardware/firmware revision, allocates device state and a workqueue, enables PCI, maps BAR0/BAR1, allocates a two-channel coherent DMA buffer, and enables the device. Optional SPI is initialized for old firmware or `spi_enable`. New firmware continues through I2C adapter setup, DVB frontend/tuner/SEC attachment for both ports, CI registration, DMA register setup, and IRQ registration. Streaming starts when vb2 queues call `start_streaming()`, enabling the relevant DMA IRQ/run bit. DMA IRQs compute how much ring data arrived, queue a worker, and the worker copies complete 128-packet TS buffers into vb2 buffers before marking them done.

## Dependencies
The file depends on PCI, DMA, workqueues, timers, videobuf2 DVB/V4L2 plumbing, and tuner/frontend modules `cxd2841er`, `horus3a`, `ascot2e`, `helene`, and `lnbh25`. It calls helper APIs implemented in the listed NetUP CI, I2C, and SPI files through declarations in `netup_unidvb.h`.

## Integration Points
The driver registers a `pci_driver` for NetUP vendor/device IDs `0x1b55:0x18f6` and `0x1b55:0x18f7`. Its DVB buses expose two logical adapters, each with satellite and terrestrial/cable frontend choices sharing one DMA queue. The vb2 queues feed DVB demux infrastructure through the frontend list registered by `vb2_dvb_register_bus()`.

## Risks
The teardown path frees IRQ after disabling/removing most subsystems, so ordering is sensitive if interrupts remain pending. Old firmware returns success after partial initialization, relying on remove paths to honor `old_fw`. DMA wrap handling depends on hardware current-address sanity and resets `data_size` to zero after each worker pass, so lost interrupts are only ratelimited. Several frontend attach failures collapse to `-EINVAL`.

## Test/Build Signals
Build requires the selected frontend/tuner modules and videobuf2 DVB support. Runtime success is visible through "DVB init done", CI adapter init logs, DMA buffer address logs, and final device initialized log. Useful failure signals are firmware revision warnings, I2C/DVB/CI/DMA setup errors, and unknown interrupt reports.
