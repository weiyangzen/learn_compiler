# Research: sources/linux/drivers/media/pci/tw68/tw68-core.c

## Purpose
`tw68-core.c` is the PCI, hardware-reset, interrupt, and power-management core for Techwell TW68xx analog video capture cards. It probes supported PCI IDs, initializes device registers, maps MMIO, registers the V4L2 video device through the video layer, and handles top-level interrupts.

## Important APIs/data structures
Important entry points are `tw68_initdev()`, `tw68_finidev()`, `tw68_irq()`, `tw68_hw_init1()`, `tw68_suspend()`, and `tw68_resume()`. Module parameters include `latency`, `video_nr[]`, and `card[]`. The main state is `struct tw68_dev`, especially `vdecoder`, MMIO pointers, interrupt masks, V4L2 state, active queue, and current format/norm.

## Control flow
Probe allocates state, names/registers the V4L2 device, enables PCI, optionally sets PCI latency, reads revision/latency, sets bus mastering and a 32-bit DMA mask, identifies decoder type from PCI device ID, requests/remaps MMIO, performs register initialization in `tw68_hw_init1()`, requests a shared IRQ, calls `tw68_video_init2()` to register the video node, and enables interrupts. The IRQ handler masks status with `pci_irqmask`, loops up to ten times while work remains, dispatches video status to `tw68_irq_video_done()`, and disables interrupt masks on unhandled storms. Remove stops DMA/FIFO, disables interrupts, unregisters video/control resources, unmaps MMIO, releases the memory region, and unregisters V4L2.

## Dependencies
The file depends on PCI, V4L2 core, IRQ, DMA mask, MMIO resource management, PM helpers, and local video helpers from `tw68-video.c`. It uses register definitions from `tw68-reg.h`.

## Integration points
`tw68_hw_init1()` calls `tw68_video_init1()` to set up controls before the video device is registered. Runtime video interrupts are delegated to `tw68_irq_video_done()`. Suspend/resume coordinates with vb2 queue state and `tw68_video_start_dma()` for active capture recovery.

## Risks
Register initialization writes many hardware-specific magic values; regressions may only show on particular TW6800/TW6801/TW6804 variants. The interrupt loop disables all PCI IRQ mask bits on repeated unhandled status, which avoids storms but stops capture. Resume assumes an active buffer exists when restarting DMA, so empty-list cases deserve care. Manual MMIO resource management requires every failure path to unmap/release correctly.

## Test/build signals
Build signals include successful `tw68.o` compilation and PCI ID definitions availability. Runtime signals include probe logs, video node registration, successful capture interrupts, no "interrupt not handled" mask clearing during normal streaming, suspend/resume with active capture, and clean unload.
