# Research: sources/linux/drivers/media/pci/tw686x/tw686x-core.c

## Purpose
This file is the PCI/module core for the Techwell/Intersil TW6864/TW6865/TW6868/TW6869 capture driver. It owns device allocation, PCI enablement, MMIO mapping, global DMA register setup, IRQ registration, hot-unplug-aware teardown, and the shared interrupt dispatcher for video and audio channels.

## Important APIs/Data Structures
The primary object is `struct tw686x_dev` from `tw686x.h`, populated with PCI identity, channel arrays, DMA mode, MMIO base, V4L2 device, audio card, and delayed DMA state. Module parameters are `dma_interval` for the DMA interrupt coalescing register and `dma_mode` for selecting `memcpy`, `contig`, or `sg`. Public helpers `tw686x_enable_channel()` and `tw686x_disable_channel()` coordinate shared `DMA_CHANNEL_ENABLE` and `DMA_CMD` state.

## Control Flow
`tw686x_probe()` allocates `tw686x_dev`, per-channel video/audio arrays, enables PCI bus mastering, sets a 32-bit DMA mask, maps BAR0, resets hardware, disables DMA, configures DMA diagnostics/timers, registers V4L2 video and optional audio, and requests the shared IRQ. `tw686x_irq()` reads and clears `INT_STATUS`, samples FIFO status, dispatches video requests to `tw686x_video_irq()` and audio requests to `tw686x_audio_irq()`, and schedules channel reset through `tw686x_reset_channels()` plus `dma_delay_timer` when needed. `tw686x_remove()` frees IRQs, video/audio resources, timer, PCI mappings, and then clears `dev->pci_dev` under lock before dropping the V4L2 device reference.

## Dependencies
It depends on PCI core APIs, DMA mask setup, Linux timers, IRQ handling, V4L2 device lifetime, and the register map in `tw686x-regs.h`. It delegates channel-specific work to `tw686x-video.c` and the audio implementation declared in `tw686x.h`.

## Integration Points
The PCI ID table maps supported chips to the maximum channel count and the second-generation SG-table flag. Video and audio IRQ handlers report reset masks back to the core. `tw686x_dev_release()` is tied into `v4l2_device.release` so resources survive until all open file handles close after hardware removal.

## Risks
The comments document hardware instability when programming DMA while streaming and possible spontaneous PCIe link loss. The delayed DMA enable path minimizes register traffic but adds subtle pending-register state protected by `dev->lock`. Reset masks use wide bit operations, so channel numbering must remain consistent between audio/video and register layout.

## Test/Build Signals
Build coverage requires `tw686x-video.c`, `tw686x-regs.h`, `tw686x.h`, and the audio implementation. Runtime signals include successful PCI probe logs, video device registration, optional audio warning only on audio init failure, IRQ handling without `IRQ_NONE` storms, and clean removal without DMA or timer use after `dev->pci_dev` is cleared.
