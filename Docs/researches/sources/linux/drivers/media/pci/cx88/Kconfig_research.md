# Research: sources/linux/drivers/media/pci/cx88/Kconfig

## Purpose

This Kconfig file defines the selectable build features for the Conexant cx2388x/cx88 media driver stack. It separates the base analog V4L2 driver, ALSA DMA audio, Blackbird MPEG encoder, DVB/ATSC support, VP-3054 secondary I2C support, and the internal MPEG transport module.

## Important APIs/Data Structures

- `VIDEO_CX88` is the base tristate symbol for cx2388x V4L2 TV-card support and produces the user-visible `cx8800` module according to the help text.
- `VIDEO_CX88_ALSA` enables direct DMA audio capture through ALSA and selects `SND_PCM`.
- `VIDEO_CX88_BLACKBIRD` enables cx23416 MPEG encoder support and selects `VIDEO_CX2341X`.
- `VIDEO_CX88_DVB` enables DVB/ATSC support and selects `VIDEOBUF2_DVB` plus many demodulator/tuner drivers when `MEDIA_SUBDRV_AUTOSELECT` is active.
- `VIDEO_CX88_ENABLE_VP3054` and `VIDEO_CX88_VP3054` model optional secondary GPIO-I2C support for boards such as DNTV Live! DVB-T Pro.
- `VIDEO_CX88_MPEG` is an internal tristate that becomes available when DVB or Blackbird support needs the shared cx8802 MPEG transport engine.

## Control Flow

- Configuration starts with `VIDEO_CX88`; all optional cx88 features depend on it directly or indirectly.
- Enabling ALSA, Blackbird, or DVB selects the supporting subsystem symbols needed by those modules.
- Enabling DVB with automatic subdevice selection pulls in the broad set of supported frontend and tuner drivers used by `cx88-dvb.c`.
- `VIDEO_CX88_MPEG` defaults to enabled when either DVB or Blackbird is enabled, causing the shared cx8802 transport module to be built.
- VP-3054 support is split into a visible boolean policy option and a hidden tristate implementation symbol.

## Dependencies

- The base driver depends on `VIDEO_DEV`, `PCI`, `I2C`, and `RC_CORE`.
- Base selections include `I2C_ALGOBIT`, `VIDEOBUF2_DMA_SG`, `VIDEO_TUNER`, `VIDEO_TVEEPROM`, and conditionally `VIDEO_WM8775`.
- ALSA support depends on `SND`; DVB support depends on `DVB_CORE`.
- DVB autoselection references demodulator, satellite-control, and tuner symbols such as `DVB_MT352`, `DVB_ZL10353`, `DVB_CX24116`, `DVB_STV0900`, `DVB_DS3000`, `DVB_TS2020`, and `MEDIA_TUNER_SIMPLE`.

## Integration Points

- The symbols defined here are consumed by the cx88 `Makefile` to choose `cx88xx`, `cx8800`, `cx8802`, `cx88-alsa`, `cx88-blackbird`, `cx88-dvb`, and `cx88-vp3054-i2c` objects.
- Optional symbols determine whether code paths guarded by `IS_ENABLED(CONFIG_VIDEO_CX88_VP3054)` in the DVB implementation can use the secondary I2C bus.
- The help text communicates module names to users and packagers, tying Kconfig selections to loadable module artifacts.
- `MEDIA_SUBDRV_AUTOSELECT` controls whether board-specific frontend dependencies are pulled automatically or must be provided manually.

## Risks

- The DVB symbol selects many optional frontend drivers only under `MEDIA_SUBDRV_AUTOSELECT`. Minimal configurations without those modules can build but fail to attach frontends at runtime.
- `VIDEO_CX88_MPEG` is hidden and depends on either DVB or Blackbird. Incorrect dependency changes could break shared cx8802 support for both features.
- VP-3054 has a visible enable flag and a hidden implementation symbol; mismatched dependencies would leave board support compiled out even when the user expects it.
- The base driver selects `VIDEO_WM8775` only when autoselect is enabled, so audio subdevice behavior can vary by configuration.

## Test/Build Signals

- Build signal: enabling only `VIDEO_CX88` should build the base analog modules through the Makefile.
- Feature build signals: enabling `VIDEO_CX88_ALSA`, `VIDEO_CX88_BLACKBIRD`, or `VIDEO_CX88_DVB` should add the corresponding module and dependencies.
- Configuration signal: enabling DVB or Blackbird should make `CONFIG_VIDEO_CX88_MPEG` active and build the shared MPEG object.
- Runtime signal: DVB board probing should find frontend modules when `MEDIA_SUBDRV_AUTOSELECT` has selected the needed demodulator/tuner drivers.
