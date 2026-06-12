# Research: sources/linux/drivers/media/usb/em28xx/Kconfig

## Purpose
`Kconfig` defines build-time configuration entries for Empia EM28xx USB media devices and optional analog V4L2, ALSA audio, DVB/ATSC, and remote-control support.

## Important APIs/Data Structures
The file defines `VIDEO_EM28XX`, `VIDEO_EM28XX_V4L2`, `VIDEO_EM28XX_ALSA`, `VIDEO_EM28XX_DVB`, and `VIDEO_EM28XX_RC`. It expresses dependencies and `select` relationships for V4L2, I2C, sound, DVB core, rc-core, demodulators, tuners, GPIO legacy support, and helper libraries.

## Control Flow
Kconfig has no runtime control flow. During kernel configuration, enabling the base `VIDEO_EM28XX` symbol makes optional submodules available. `MEDIA_SUBDRV_AUTOSELECT` controls automatic selection of many frontend/tuner dependencies for DVB and analog support.

## Dependencies
Base support depends on `VIDEO_DEV` and `I2C`, and selects `VIDEO_TUNER` and `VIDEO_TVEEPROM`. V4L2 depends on the base driver and selects videobuf2 plus analog decoders/sensors. ALSA depends on sound. DVB depends on `DVB_CORE`. RC depends on rc-core and has a built-in/module consistency guard.

## Integration Points
The symbols map directly to object targets in the local `Makefile`. They also determine whether broader media subsystem demodulator/tuner modules are selected for em28xx boards.

## Risks
The DVB symbol selects many optional components, so configuration changes can expand build scope significantly. The `VIDEO_EM28XX_RC` dependency prevents an invalid built-in driver from depending on modular rc-core, which should be preserved.

## Test/Build Signals
Configuration tests should verify module and built-in combinations for base, V4L2, ALSA, DVB, and RC. Build output should produce the object modules named in help text and the Makefile when the corresponding symbols are enabled.
