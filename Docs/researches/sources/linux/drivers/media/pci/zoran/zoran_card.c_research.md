# Research: sources/linux/drivers/media/pci/zoran/zoran_card.c

## Purpose
This file owns PCI probe/remove, board detection, card tables, I2C bus registration, videocodec registration/attachment, initial hardware setup, video device allocation, JPEG default validation, controls, debugfs, and module metadata for the Zoran driver.

## Important APIs/Data Structures
Module parameters include `card`, `default_input`, `default_mux`, `default_norm`, `video_nr`, and exported `pass_through`. `zoran_cards[]` describes supported boards, their I2C decoder/encoder names and addresses, codec/VFE types, inputs, norms, GPIO/GPCS wiring, interrupt bits, polarity, and init callbacks. `zr36067_pci_tbl[]` maps PCI subsystem IDs to card types.

## Control Flow
`zoran_probe()` sets DMA constraints, allocates `struct zoran`, registers V4L2 controls, enables PCI, selects/validates the card type, requests regions/MMIO/IRQ, adjusts latency, resets the ZR36057, initializes I2C subdevices, registers codec templates, resets and attaches codec/VFE instances, initializes hardware/video devices through `zr36057_init()`, then creates debugfs. Error labels unwind IRQ, I2C, codecs, V4L2, and PCI resources. `zoran_remove()` tears down debugfs, queues, codecs, I2C, PCI bus mastering, IRQ, DMA status tables, video device, controls, and V4L2 registration.

## Dependencies
It depends on PCI, V4L2, I2C algo-bit/subdev helpers, debugfs, VB2 DMA-contig, `videocodec`, local hardware helpers in `zoran_device.c`, queue ops in `zoran_driver.c`, and optional codec modules.

## Integration Points
Card-specific guest-bus read/write functions are passed into `struct videocodec_master`. I2C subdevices are called later through `decoder_call()` and `encoder_call()`. `zoran_check_jpg_settings()` is reused by ioctls and JPEG quality controls.

## Risks
Probe has a long resource chain with many hardware-dependent failure points. Auto-detection is impossible for revision 1 ZR36057 cards without a module parameter. JPEG setting normalization mutates caller-provided settings; callers use a `try` flag to decide whether corrections are acceptable. Debugfs depends on `DEBUG_FS`, reflected in Kconfig.

## Test/Build Signals
Build signals include successful optional compilation for DC30/ZR36060 codec paths. Runtime signals include card detection logs, I2C decoder/encoder creation, codec attach type checks, video device registration, debugfs `debug` output, and clean probe unwind on missing codecs or subdevices.
