# Research: sources/linux/drivers/media/pci/cx25821/cx25821-core.c

## Purpose
Implements the main cx25821 PCI/V4L2 driver: device probing/removal, MMIO setup, register initialization, SRAM channel descriptors, DMA RISC program generation, video interrupt dispatch, and shared helper exports.

## Important APIs/data structures
- `cx25821_sram_channels[]` maps video/audio SRAM channels to command, IQ, CDT, FIFO, DMA, interrupt, VIP, and pixel-format registers.
- Module parameters `debug` and `card[]` influence logging and board selection.
- Exported helpers include `cx25821_sram_channel_setup_audio`, `cx25821_sram_channel_dump_audio`, `cx25821_dev_unregister`, `cx25821_riscmem_alloc`, `cx25821_risc_databuffer_audio`, `cx25821_print_irqbits`, and `cx25821_dev_get`.
- PCI driver entry points are `cx25821_initdev` and `cx25821_finidev`.

## Control flow
Module init registers a PCI driver for vendor/device entries. Probe allocates `cx25821_dev`, registers a V4L2 device, enables PCI, calls `cx25821_dev_setup`, sets DMA mask, and requests a shared IRQ. Device setup initializes locks, board/channel state, I2C bus 0 register addresses, MMIO reservation/mapping, hardware registers, I2C registration, Medusa video, V4L2 video devices, and revision logging. Hardware initialization shuts down engines, clears interrupts, programs PLLs and video modes, sets every capture channel to VIP 4:2:2, initializes video/audio SRAM, and configures GPIO. IRQ handling reads `PCI_INT_STAT`, dispatches per-video-channel statuses to `cx25821_video_irq`, and acknowledges PCI bits. Removal shuts down hardware, frees IRQ, unregisters video/I2C, unmaps MMIO, unregisters V4L2, and frees the device.

## Dependencies
Depends on PCI, V4L2 device registration, DMA coherent allocation, scatterlist DMA metadata, I2C registration, GPIO/Medusa/video helpers, and register/SRAM constants from local headers.

## Integration points
This file is the hub for `cx25821-video.c`, `cx25821-i2c.c`, `cx25821-gpio.c`, `cx25821-medusa-video.c`, and `cx25821-alsa.c`. The ALSA module later locates devices from this PCI driver and uses exported DMA/SRAM helpers.

## Risks
The probe path registers video devices before requesting the IRQ, so partial failures need careful unwinding. `dev->board` is hard-coded and only device ID `0x8210` is accepted. RISC generation assumes scatterlists cover all requested bytes and uses `BUG_ON` for size overflow. `cx25821_set_pixel_format` writes `dev->channels[channel_select]` even when the guard fails for the register write.

## Test/build signals
Build requires all local objects in `cx25821-y` and kernel media/PCI APIs. Runtime signals are successful PCI probe logs, MMIO mapping, I2C adapter registration, video node creation, valid revision read, frame interrupts, and clean teardown without leaked regions or IRQs.
