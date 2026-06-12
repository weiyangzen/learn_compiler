# Research: sources/linux/drivers/media/pci/bt8xx/Kconfig

## Purpose

This Kconfig file defines the selectable build options for Brooktree/Conexant Bt8xx media support in the PCI media tree. It exposes one analog Video4Linux driver option for BT848-family frame grabbers and one DVB/ATSC option for Bt878-based cards that use the Bt8xx bridge to transfer compressed MPEG transport streams.

## Important APIs/Data Structures

- `config VIDEO_BT848`: tristate option labeled `BT848 Video For Linux`. When enabled, it builds the `bttv` module/object set.
- `config DVB_BT8XX`: tristate option labeled `DVB/ATSC Support for bt878 based TV cards`. When enabled, it builds DVB support objects for compatible Bt878 cards.
- Dependency declarations gate the options on PCI, I2C, V4L2, remote-control core, radio support, and DVB core as appropriate.
- `select` declarations pull in helper subsystems and common media subdrivers such as `I2C_ALGOBIT`, `VIDEOBUF2_DMA_SG`, tuner/eeprom helpers, optional audio chips, DVB frontends, and tuner-simple support.

## Control Flow

Kconfig evaluation first exposes `VIDEO_BT848` only when its dependencies are met: PCI, I2C, `VIDEO_DEV`, `RC_CORE`, and `MEDIA_RADIO_SUPPORT`. Selecting it also selects the bttv driver's expected helper libraries and, when `MEDIA_SUBDRV_AUTOSELECT` is active, known analog audio/RDS subdrivers.

`DVB_BT8XX` depends on `DVB_CORE`, PCI, I2C, and `VIDEO_BT848`. This explicitly models that DVB support for these cards builds on the base bttv infrastructure. With automatic subdriver selection, it selects several DVB demod/front-end drivers and `MEDIA_TUNER_SIMPLE`.

## Dependencies

The file is declarative but encodes important subsystem dependencies: PCI bus enumeration, I2C adapters/subdevices, Video4Linux device core, remote control support, radio-adapter infrastructure, DVB core, and optional media frontend/audio/tuner modules. The user-visible help text also references `Documentation/admin-guide/media/bttv.rst` for bttv-specific guidance.

## Integration Points

The options feed directly into the sibling `Makefile`: `CONFIG_VIDEO_BT848` controls `bttv.o`, while `CONFIG_DVB_BT8XX` controls `bt878.o`, `dvb-bt8xx.o`, `dst.o`, and `dst_ca.o`. The dependency from `DVB_BT8XX` to `VIDEO_BT848` ensures the DVB path can rely on symbols and board metadata provided by the analog bttv driver.

## Risks

- Overusing `select` can force-enable subdrivers without their prompts being visible, so the dependency list must stay aligned with the selected drivers' own requirements.
- `DVB_BT8XX` cannot be enabled without `VIDEO_BT848`; changing that relationship would require auditing shared symbols and runtime initialization order.
- The analog option depends on `MEDIA_RADIO_SUPPORT`, so configurations that want only capture without radio infrastructure are intentionally excluded by this file.

## Test/Build Signals

Useful signals are Kconfig visibility under valid media configurations, successful `allyesconfig`/`allmodconfig` resolution, and correct module composition: `bttv` for `VIDEO_BT848=m` and the DVB Bt8xx objects for `DVB_BT8XX=m`. A configuration test should verify that enabling `DVB_BT8XX` also enables or prompts for the base bttv support and selected DVB frontends when `MEDIA_SUBDRV_AUTOSELECT` is set.
