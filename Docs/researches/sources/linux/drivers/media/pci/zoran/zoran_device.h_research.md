# Research: sources/linux/drivers/media/pci/zoran/zoran_device.h

## Purpose
This header declares the low-level hardware control API exported by `zoran_device.c` and the I2C subdevice call macros used by the Zoran card and driver layers.

## Important APIs/Data Structures
It declares GPIO access, post-office guest-bus reads/writes, JPEG codec sleep/reset/start/control functions, raw capture setup, interrupt counter helpers, IRQ handler `zoran_irq()`, status-command feeding, PCI master control, hardware initialization, and controller restart. It also declares `zoran_formats[]` and external `pass_through`.

## Control Flow
There is no executable control flow. The declarations partition hardware operations from higher-level probe and V4L2 queue logic. Macros `decoder_call()` and `encoder_call()` wrap `v4l2_subdev_call()` for the active decoder and encoder subdevices.

## Dependencies
The header assumes `struct zoran`, `enum zoran_codec_mode`, and `struct zoran_format` are defined by `zoran.h`. It depends on V4L2 subdevice APIs through the included headers in consumers.

## Integration Points
`zoran_card.c` uses the hardware API during probe, card init, codec attach, and removal. `zoran_driver.c` uses it in queue start/stop and raw buffer programming. Codec setup indirectly relies on post-office access through master read/write callbacks defined in `zoran_card.c`.

## Risks
The macros do not check for missing decoder/encoder pointers, so probe must ensure required subdevices exist before later hardware initialization. The declared functions operate on live hardware and generally assume the caller has serialized mode transitions through `zr->lock` or streaming state.

## Test/Build Signals
Compilation catches mismatches between hardware helpers and callers. Runtime signals include decoder/encoder subdevice calls succeeding, IRQ handler registration using `zoran_irq()`, and stable transitions through `zoran_init_hardware()` and `zr36057_restart()`.
