# Research: sources/linux/drivers/media/dvb-frontends/Kconfig

## Purpose
This Kconfig file defines the selectable DVB frontend, tuner, SEC, and related demodulator driver symbols under `MEDIA_DIGITAL_TV_SUPPORT`. It groups frontends by broadcast family and controls which C objects from the sibling Makefile are visible, defaulted, and dependency-checked.

## Important APIs/data structures
- `menu "Customise DVB Frontends"` is shown when ancillary subdrivers are not hidden.
- `config DVB_AF9013`, `DVB_AF9033`, `DVB_AS102_FE`, `DVB_ASCOT2E`, `DVB_ATBM8830`, `DVB_A8293`, `DVB_AU8522`, `DVB_AU8522_DTV`, and `DVB_AU8522_V4L` are the symbols relevant to this work item.
- Most visible frontend symbols are `tristate`, depend on `DVB_CORE` and usually `I2C`, and default to module builds when `MEDIA_SUBDRV_AUTOSELECT` is disabled.
- Helper selections include `REGMAP`, `REGMAP_I2C`, and base `DVB_AU8522` selected by AU8522 digital or analog variants.

## Control flow
Kconfig control flow is declarative. The top-level `if MEDIA_DIGITAL_TV_SUPPORT` gates the whole file. Category comments split multistandard, DVB-S, DVB-T, DVB-C, ATSC, ISDB, terrestrial tuner, and SEC/control entries. Visibility and buildability follow `depends on`, while selected helper libraries are pulled in by `select`.

## Dependencies
The file depends on the kernel Kconfig system and media core symbols such as `MEDIA_DIGITAL_TV_SUPPORT`, `MEDIA_HIDE_ANCILLARY_SUBDRV`, `MEDIA_SUBDRV_AUTOSELECT`, `DVB_CORE`, `I2C`, `I2C_MUX`, `VIDEO_DEV`, and regmap helper symbols. It also sources the nested Sony `cxd2880/Kconfig`.

## Integration points
The sibling Makefile maps these symbols to objects, for example `CONFIG_DVB_A8293` to `a8293.o`, `CONFIG_DVB_AF9013` to `af9013.o`, `CONFIG_DVB_AF9033` to `af9033.o`, `CONFIG_DVB_AS102_FE` to `as102_fe.o`, `CONFIG_DVB_ASCOT2E` to `ascot2e.o`, `CONFIG_DVB_ATBM8830` to `atbm8830.o`, and AU8522 symbols to common, digital, or V4L objects.

## Risks
Several symbols are auto-selected support drivers, so changing dependencies can hide drivers from board drivers or USB bridge drivers that expect them. `DVB_AF9033`, `DVB_ASCOT2E`, and `DVB_ATBM8830` are placed under the SEC-control section even though they are demodulator/tuner entries, which can mislead maintainers. Missing `select REGMAP*` dependencies would surface as link or compile failures rather than obvious Kconfig errors.

## Test/build signals
Useful build signals are `.config` entries for the requested `CONFIG_DVB_*` symbols, successful menu visibility with `MEDIA_HIDE_ANCILLARY_SUBDRV=n`, and object emission by the Makefile. Dependency failures appear as hidden symbols or missing helper APIs during compilation.
