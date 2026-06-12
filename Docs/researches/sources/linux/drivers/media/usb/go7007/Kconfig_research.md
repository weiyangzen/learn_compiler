# Research: sources/linux/drivers/media/usb/go7007/Kconfig

## Purpose

This Kconfig file exposes configuration options for the WIS GO7007 MPEG encoder support, its USB transport driver, its USB firmware loader, and Sensoray 2250/2251 board support.

## Important APIs/Data Structures

- `config VIDEO_GO7007` defines the core GO7007 encoder module and selects common media/audio dependencies.
- `config VIDEO_GO7007_USB` enables USB support on top of the core encoder.
- `config VIDEO_GO7007_LOADER` enables the firmware loader and defaults to `y` when the core driver is enabled.
- `config VIDEO_GO7007_USB_S2250_BOARD` enables Sensoray 2250/2251 support.

## Control Flow

Kconfig has no runtime flow. During kernel configuration, user selections and dependency resolution decide which symbols are enabled. Those symbols then drive object inclusion in the go7007 Makefile.

## Dependencies

- The core symbol depends on `VIDEO_DEV`, `I2C`, `SND`, and `USB`.
- The core symbol selects `VIDEOBUF2_VMALLOC`, `VIDEO_TUNER`, `CYPRESS_FIRMWARE`, `SND_PCM`, and several optional media subdrivers under `MEDIA_SUBDRV_AUTOSELECT`.
- USB support depends on both `VIDEO_GO7007` and `USB`.
- Sensoray support depends on `VIDEO_GO7007_USB` and `USB`.

## Integration Points

- Symbols defined here are consumed by `sources/linux/drivers/media/usb/go7007/Makefile`.
- Auto-selected subdrivers provide tuner, decoder, audio, and sensor components used by board-specific GO7007 code.
- Help text defines the module names users should expect: `go7007`, `go7007-usb`, `go7007-loader`, and `s2250`.

## Risks

- Overly broad `select` usage can force subdrivers into builds unexpectedly, while missing selects produce link or runtime probe failures.
- `VIDEO_GO7007` depends on both sound and USB even though the file splits core and USB support; changing this can alter valid build matrices.
- Loader defaulting to `y` means disabling loader support must be explicit.

## Test/Build Signals

- `olddefconfig` or menuconfig should expose all four symbols with the intended dependency gating.
- Build signals are the corresponding objects selected by the Makefile for built-in or module builds.
- Modular builds should produce the module names described by the help text.
