# Research: sources/linux/drivers/media/pci/zoran/Kconfig

## Purpose
This Kconfig file exposes the deprecated Zoran ZR36057/ZR36067 V4L2 driver and its board/codec feature switches. It controls whether the `zr36067` module is built and which companion I2C decoder/encoder and codec support code is selected.

## Important APIs/Data Structures
The main symbol is `VIDEO_ZORAN`, a tristate depending on `PCI`, `I2C_ALGOBIT`, `VIDEO_DEV`, `DEBUG_FS`, and not `ALPHA`. Board symbols include `VIDEO_ZORAN_DC30`, `VIDEO_ZORAN_ZR36060`, `VIDEO_ZORAN_BUZ`, `VIDEO_ZORAN_DC10`, `VIDEO_ZORAN_LML33`, `VIDEO_ZORAN_LML33R10`, and `VIDEO_ZORAN_AVS6EYES`.

## Control Flow
There is no runtime control flow. Configuration choices determine which object files and external media subdevice drivers are included. `VIDEO_ZORAN` selects `VIDEOBUF2_DMA_CONTIG`; board options conditionally select I2C decoder/encoder drivers such as ADV7170/ADV7175, BT819/BT856/BT866, KS0127, SAA711x/SAA7110, SAA7185, and VPX3220.

## Dependencies
The symbols align with `Makefile` object selection and with card definitions in `zoran_card.c`, which name the expected I2C subdevices and codec types. Debugfs is required because the driver creates debug entries and exposes codec information.

## Integration Points
When `VIDEO_ZORAN` is enabled, `Makefile` builds `zr36067.o`. `VIDEO_ZORAN_DC30` adds ZR36050 and ZR36016 codec support. `VIDEO_ZORAN_ZR36060` adds ZR36060 support and gates several board options.

## Risks
The dependency and select matrix must match the card table. Enabling a board without the right decoder/encoder selection would make probe fail during I2C subdevice creation. The explicit `!ALPHA` dependency likely reflects architecture-specific DMA or legacy bus assumptions.

## Test/Build Signals
Configuration tests should verify that each board option produces the expected object list and selected I2C drivers. Build output should produce module `zr36067` when `VIDEO_ZORAN=m`, with additional codec objects included according to DC30/ZR36060 choices.
