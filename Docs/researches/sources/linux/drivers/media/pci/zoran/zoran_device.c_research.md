# Research: sources/linux/drivers/media/pci/zoran/zoran_device.c

## Purpose
This file implements low-level ZR36057/ZR36067 hardware programming: GPIO and guest-bus access, JPEG codec reset/sleep, raw memory grab setup, VFE/JPEG register programming, status-command queue feed/reap, IRQ handling, PCI bus-master toggling, hardware initialization, and controller restart.

## Important APIs/Data Structures
Key functions include `GPIO()`, `post_office_read/write/wait()`, `jpeg_codec_sleep()`, `jpeg_codec_reset()`, `zr36057_set_memgrab()`, `jpeg_start()`, `zr36057_enable_jpg()`, `zoran_feed_stat_com()`, `zoran_irq()`, `zoran_init_hardware()`, and `zr36057_restart()`. It uses `struct zoran` fields such as card wiring, timing, JPEG settings, status-command DMA tables, queue indices, active buffers, and interrupt counters.

## Control Flow
Raw capture flow programs VFE geometry, writes top/bottom buffer addresses, enables snapshot/frame-grab, and on VSYNC IRQ calls `zr_set_buf()`. JPEG flow calls `zr36057_enable_jpg()` to configure decoder/encoder routing, codec/VFE mode, JPEG tables and controller registers; `zoran_feed_stat_com()` moves queued VB2 buffers into the hardware status-command table; `jpeg_start()` arms codec transfer and interrupts; `zoran_irq()` reaps completed status-command entries and feeds more buffers.

## Dependencies
It depends on `zr36057.h` register bits, V4L2 subdevice calls via macros from `zoran_device.h`, VB2 DMA-contig addresses, PCI quirk flags, and codec callbacks attached through `videocodec`.

## Integration Points
`zoran_card.c` invokes reset/init functions during probe and removal. `zoran_driver.c` invokes memory grab and JPEG enable paths from VB2 start/stop streaming. I2C decoder/encoder subdevices are controlled for input routing, streaming, standards, and pass-through behavior.

## Risks
`post_office_wait()` busy-waits with a TODO for timeout, so a stuck guest bus can hang the caller. Queue feed/reap assumes spinlock discipline and correct status-command ownership bits. Hardware mode transitions touch many GPIO, IRQ, codec, VFE, and encoder/decoder states; wrong order can lose frames or wedge the JPEG path.

## Test/Build Signals
Runtime signals include successful raw frame interrupts, JPEG IRQs only in motion modes, increasing frame counters, buffers completed with payload sizes, no queue underrun errors, and stable start/stop streaming across raw and MJPEG modes.
