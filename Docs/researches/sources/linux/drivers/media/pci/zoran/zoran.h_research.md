# Research: sources/linux/drivers/media/pci/zoran/zoran.h

## Purpose
This is the main shared header for the Zoran ZR36057/ZR36067 driver. It defines card identity, format and settings structures, global device state, register access macros, debug helpers, and queue helper prototypes used by the card, device, driver, and codec layers.

## Important APIs/Data Structures
`struct zoran` is the central device state, holding V4L2, VB2, I2C, subdevice, codec, PCI/MMIO, format, JPEG settings, queue indices, status-command DMA memory, interrupt counters, in-use buffers, and debugfs state. `struct card_info` describes board-specific I2C chips, inputs, TV norms, interrupt bits, GPIO/GPCS wiring, VFE polarity, and init hook. `struct zoran_format`, `struct zoran_v4l_settings`, and `struct zoran_jpg_settings` describe raw and MJPEG capture/playback formats. `struct zr_buffer` wraps a VB2 V4L2 buffer.

## Control Flow
The header provides inline `vb2_to_zr_buffer()` and `to_zoran()` helpers plus `btread`/`btwrite` macros for MMIO. Runtime flow is implemented in other files against these shared structures.

## Dependencies
It includes PCI, I2C bit-bang, V4L2, VB2 core/V4L2/dma-contig, debugfs, and local `zr36057.h`. It declares queue APIs implemented in `zoran_driver.c`.

## Integration Points
`zoran_card.c` fills `struct card_info`, performs PCI/I2C/codec setup, and allocates the status-command tables. `zoran_device.c` programs hardware using `btread`/`btwrite`. `zoran_driver.c` uses format/settings fields to implement ioctls and queue operations. Codec code uses `struct tvnorm` and JPEG marker/control definitions via `videocodec.h`.

## Risks
The structure contains many fields for raw capture, compressed capture, playback, counters, and debug state; mode transitions must keep them consistent. The `btread`/`btwrite` macros depend on a local variable named `zr`, making call sites concise but context-sensitive. `BUZ_MAX_WIDTH` and `BUZ_MAX_HEIGHT` read from `zr->timing`, so callers must set a valid norm first.

## Test/Build Signals
Compilation validates shared layout and macro visibility. Runtime signals include correct card-specific geometry, queue indexing, debugfs output, and consistent MMIO access across card/device/driver files.
