# Research: sources/linux/sound/hda/codecs/side-codecs/tas2781_hda_spi.c

## Purpose

`tas2781_hda_spi.c` is the SPI HDA side-codec driver for TAS2781 amplifiers. It implements SPI-specific register access quirks, ACPI amp indexing, HDA component binding, firmware/control setup, playback tuning hooks, and runtime/system power management.

## Important APIs and Data Structures

- `struct tas2781_hda_spi_priv` stores three SPI-specific ALSA control pointers.
- `tasdevice_ranges[]` and `tasdevice_regmap` define the paged/booked SPI regmap window.
- SPI access shims `tasdevice_spi_dev_read()`, `tasdevice_spi_dev_bulk_read()`, and `tasdevice_spi_dev_update_bits()` handle dummy-byte reads for non-book-zero or high-page accesses.
- `tasdevice_spi_change_chn_book()` restricts book switching to the current component channel.
- `tas2781_spi_reset()` performs GPIO or software reset.
- `tascodec_spi_init()` requests RCA firmware asynchronously.
- `tasdevice_spi_init()` installs SPI-specific callbacks into `tasdevice_priv`.
- Volume helpers handle analog and digital controls through SPI accessors.
- `tas2781_read_acpi()` reads `ti,dev-index`, assigns `p->index`, amp count, and shared reset GPIO for index 0.
- Component and firmware callbacks bind the device, add ALSA controls, parse RCA/DSP firmware, load program zero, and save calibration.
- PM callbacks handle tuning switch, register-cache invalidation, and firmware reload after reset.

## Control Flow

Probe allocates HDA and SPI-private state, caps SPI speed, allocates `tasdevice_priv`, initializes the SPI regmap, validates a `TXNW2781` device name, stores IRQ and drvdata, reads ACPI index data using the chip select, installs SPI access callbacks, enables autosuspend runtime PM, and registers the component.

Bind claims the component slot for `priv->index`, resumes the device, stores the HDA codec, starts asynchronous RCA firmware loading, installs the playback hook on success, and sets the calibration catalog to HP. Firmware completion parses RCA firmware, adds profile/volume/force-load controls, removes stale DSP data, builds the per-index coefficient filename, parses DSP firmware, adds program/config controls, resets the amp, loads program zero, initializes current program/config fields, and calls shared TAS2781 calibration save.

Playback open resumes the device and switches tuning on only if DSP firmware is fully ready. Close switches tuning off and autosuspends. Runtime suspend powers down active tuning and invalidates current book/config cache. System resume reads a reset-check register; if the chip reset, it invalidates caches, reloads firmware/program zero, and restores tuning if playback was active.

## Dependencies

The file depends on Linux SPI, regmap range configuration, ACPI properties, runtime PM, firmware loading, GPIO, timing helpers, HDA codec/generic PCM constants, ASoC controls/TLV tables, TAS2781 shared firmware/device library, `hda_component`, and shared helpers from `tas2781_hda.c`.

## Integration Points

The driver registers as a SPI module matching ACPI `TXNW2781` and module ID `tas2781-hda`. It participates in the HDA component framework and adds controls to the parent HDA codec card. Firmware names include the parent codec subsystem ID and the SPI amp index. Shared TAS callbacks are overridden for SPI, but firmware parsing, program loading, tuning switch, calibration save, and removal come from the common TAS libraries.

## Risks

SPI dummy-byte behavior is register-address dependent; using the generic access path for those addresses would read or update the wrong byte. `tasdevice_spi_change_chn_book()` returns `-EXDEV` for non-current channels, so multi-device assumptions from I2C code must not leak into SPI paths. The force-firmware-load control name has a visible spelling typo (`Froce`). ACPI `ti,dev-index` must match chip selects or probe fails. System resume only reloads firmware when the reset-check register indicates reset, so missed reset detection can leave stale firmware state.

## Test and Build Signals

Build signals include SPI, regmap ranges, TAS2781 firmware library, HDA component, HDA codec, runtime PM, and namespace imports resolving. Runtime signals include successful `TXNW2781` probe, correct `ti,dev-index` mapping from chip select, valid dummy-byte SPI reads on high-page/book registers, RCA/DSP firmware parsing, per-index controls appearing, playback open/close tuning changes only after firmware readiness, calibration load, autosuspend behavior, and firmware reload after detected reset on resume.
