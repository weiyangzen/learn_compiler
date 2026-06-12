# Research: sources/linux/sound/hda/codecs/side-codecs/tas2781_hda_i2c.c

## Purpose

`tas2781_hda_i2c.c` is the I2C HDA side-codec driver for several TI smart-amplifier variants: TAS2563, TAS2770, TAS2781, and TAS5825. It discovers ACPI I2C resources, initializes the TAS shared device library, registers as an HDA component, loads RCA/DSP firmware, adds ALSA controls, handles playback hooks, and manages runtime/system PM.

## Important APIs and Data Structures

- `enum device_chip_id` distinguishes HDA TAS2563/TAS2770/TAS2781/TAS5825 handling.
- `struct tas2781_hda_i2c_priv` stores per-transport control pointers, calibration callback, and chip ID.
- `tas2781_get_i2c_res()` collects per-amp I2C slave addresses from ACPI resources.
- `tas2781_read_acpi()` finds the ACPI node, reads I2C resources, subsystem ID, optional ASUS speaker-ID GPIO, and populates `tasdevice_priv`.
- `tas2781_hda_playback_hook()` switches tuning on HDA open/close and coordinates runtime PM.
- Volume and force-firmware-load controls use `tas2781_amp_getvol()`, `tas2781_amp_putvol()`, and `tas2781_force_fwload_*()`.
- `tas2563_save_calibration()` reads older per-register EFI variables for TAS2563 calibration.
- Firmware callbacks `tasdev_fw_ready()` and `tasdevice_dspfw_init()` parse RCA/DSP firmware, add controls, select startup blocks, and save calibration.
- Component callbacks `tas2781_hda_bind()` and `tas2781_hda_unbind()` attach/detach the amp to/from an HDA component slot.
- PM callbacks implement runtime suspend/resume and system suspend/resume.

## Control Flow

Probe allocates `struct tas2781_hda`, I2C-private state, and `tasdevice_priv`, then classifies the chip by ACPI/device name. It sets chip IDs, global address support, and the calibration callback where applicable. ACPI parsing fills device addresses and speaker ID data, `tasdevice_init()` initializes shared TAS state, runtime PM is enabled, hardware reset is issued, and `component_add()` registers the side codec.

During component bind, the driver picks a calibration catalog from the parent HDA subsystem vendor, resumes the device, claims the component slot matching `priv->index`, and starts asynchronous RCA firmware loading through `tascodec_init()`. When RCA firmware is ready, it adds profile and chip-specific volume/flag controls, and for DSP-capable chips initializes DSP firmware, program/config controls, program load, pre-power-up configuration, and calibration. Playback open resumes the device and switches to active tuning; close switches to inactive tuning and autosuspends.

Suspend paths stop tuning before idle/system suspend. Resume resets per-device current book/program/config caches, resets the hardware, reloads the current program, reapplies pre-power-up blocks, and reactivates tuning if playback was active.

## Dependencies

The file depends on ACPI resource parsing, EFI, CRC, firmware, I2C, runtime PM, regmap through the TAS shared library, HDA codec/generic PCM constants, ASoC control helpers, TAS firmware libraries, TLV tables, `hda_component`, and shared helpers from `tas2781_hda.c`.

## Integration Points

This driver is both an I2C driver and an HDA component participant. It relies on ACPI HIDs `INT8866`, `TIAS2781`, `TXNW2770`, `TXNW2781`, and `TXNW5825`. The HDA parent codec supplies the sound card for controls and the subsystem ID used in firmware names. Firmware files are named from HID/device count and codec subsystem ID, with speaker ID variants when available. Shared TAS libraries perform register access, DSP parsing, program loading, volume operations, and device removal.

## Risks

Device-name classification is highly specific and includes serial-multi-instantiate naming forms; new names can fail probe. ACPI resource parsing must avoid counting the global I2C address as a real amp. Speaker-ID GPIO injection is ASUS-specific and must be removed after use. Firmware and calibration failure handling is partly non-fatal, so audio may run with defaults. Control removal assumes controls were created according to chip type; partial firmware-load failures can stress those paths. Runtime PM and playback tuning state share `codec_lock` and must remain ordered with firmware parsing.

## Test and Build Signals

Build signals include TAS2781 firmware library, HDA component, HDA codec, EFI, I2C, and TLV symbols resolving plus namespace imports. Runtime signals include correct chip classification, ACPI amp count/address discovery, optional speaker-ID read, component bind, RCA and DSP firmware parse success, expected ALSA controls per chip, calibration data load for DSP-capable parts, playback open/close tuning changes, runtime autosuspend, and successful system suspend/resume with program reload.
