# Research: sources/linux/drivers/media/tuners/Kconfig

## Purpose
Defines the Kconfig menu and symbols for the common Linux media tuner drivers. It controls which tuner modules can be selected manually or auto-selected as ancillary media subdrivers.

## Important APIs/Data Structures
The central symbol is `MEDIA_TUNER`, a tristate umbrella depending on media support categories and I2C. Per-driver symbols include `MEDIA_TUNER_E4000`, `MEDIA_TUNER_FC0011`, `MEDIA_TUNER_FC0012`, `MEDIA_TUNER_FC0013`, `MEDIA_TUNER_FC2580`, `MEDIA_TUNER_IT913X`, `MEDIA_TUNER_M88RS6000T`, `MEDIA_TUNER_MAX2165`, `MEDIA_TUNER_MC44S803`, and many additional tuner configs. Some entries select `REGMAP_I2C`; some require `VIDEO_DEV`, SPI, or radio support.

## Control Flow
Kconfig evaluates the umbrella symbol first, then either hides or shows the "Customize TV tuners" menu depending on `MEDIA_HIDE_ANCILLARY_SUBDRV`. When `MEDIA_SUBDRV_AUTOSELECT` is enabled, selected tuner symbols can default or be selected automatically; otherwise most individual drivers default to module builds.

## Dependencies
Depends on global media Kconfig symbols including `MEDIA_SUPPORT`, `MEDIA_ANALOG_TV_SUPPORT`, `MEDIA_DIGITAL_TV_SUPPORT`, `MEDIA_RADIO_SUPPORT`, `MEDIA_SDR_SUPPORT`, `MEDIA_SUBDRV_AUTOSELECT`, `MEDIA_HIDE_ANCILLARY_SUBDRV`, `I2C`, `SPI`, `VIDEO_DEV`, and `REGMAP_I2C`.

## Integration Points
The symbols here drive object selection in `drivers/media/tuners/Makefile` and conditional attach stubs in tuner headers. Demodulator and bridge drivers rely on these symbols to determine whether attach functions are real or compile-time disabled stubs.

## Risks
Wrong dependencies can build a tuner without required buses, V4L2 subdev support, or regmap support. Removing auto-select links can break existing devices that expect ancillary tuners to be pulled in with a bridge driver. Symbol renames must be mirrored in Makefile object rules and headers.

## Test/Build Signals
Signals include successful `olddefconfig`/menuconfig visibility, expected `CONFIG_MEDIA_TUNER_*` values in `.config`, and correct object inclusion for selected modules. Build failures in this directory often indicate missing dependency or Makefile/Kconfig symbol mismatches.
