# Research: sources/linux/sound/soc/codecs/tas2783-sdw.c

## Purpose
This file implements the SoundWire/SDCA ASoC driver for the TAS2783 smart amplifier. It handles SoundWire slave discovery, SDCA/MBQ regmap access, firmware download over SoundWire, UEFI calibration import, ASoC controls, DAPM mute events, playback/capture stream setup, runtime/system PM, and explicit SoundWire port preparation.

## Important APIs/Data Structures
`struct tas2783_prv` is the main private state and stores the component, SoundWire slave, optional parsed `sdca_function_data`, regmap, calibration buffer, locks, wait queue, firmware flags, and generated firmware name. Firmware parsing uses local `struct tas_fw_hdr` and `struct tas_fw_file`. Calibration uses `struct calibration_data`, `tas2783_cali_reg[]`, `TAS2783_CALI_GUID`, and constants from `tas2783.h`. `tas_regmap` and `tas2783_mbq_cfg` describe 32-bit SDCA/SDW register addresses with variable MBQ sizes. The main integration objects are `tas2783_snd_controls`, `tas_dapm_widgets`, `tas_dai_driver`, `tas_sdw_ops`, PM ops, and `tas_sdw_driver`.

## Control Flow
`tas_sdw_probe()` reads SoundWire properties, allocates private state, optionally parses SDCA smart-amp function data, initializes a SoundWire MBQ regmap in cache-only mode, and registers the ASoC component through `tas_init()`. When SoundWire status reaches `SDW_SLAVE_ATTACHED`, `tas_update_status()` syncs cache and calls `tas_io_init()`. Initialization resets the device, generates a platform-specific firmware name, requests firmware asynchronously, waits up to `TIMEOUT_FW_DL_MS`, then either writes SDCA function initialization data or a fixed `tas2783_init_seq`. `tas2783_fw_ready()` validates the binary header, iterates embedded chunks, writes each payload to its SoundWire destination address, then imports calibration from UEFI if available. Stream setup in `tas_sdw_hw_params()` requires successful firmware download, clears a latch, powers PDE23 on with retries, maps ALSA params to SoundWire stream/port config, and adds the slave to the stream; `hw_free` removes the slave and powers PDE23 off.

## Dependencies
The driver depends on Linux SoundWire core, SDCA helpers, SDCA regmap support, ALSA SoC, firmware loading, EFI variable access, CRC32, runtime PM, unaligned access helpers, and optional PCI ancestry for firmware naming. It imports the `SND_SOC_SDCA` namespace and includes local register definitions from `tas2783.h`.

## Integration Points
The SoundWire ID table matches TI manufacturer `0x0102` with TAS2783 part ID `0x0000`. ASoC exposes the `"tas2783-codec"` DAI with symmetric playback/capture, 1-4 channels, rates/formats from `tas2783.h`, and volume controls for amplifier and speaker DVC levels. DAPM paths expose `"FU21"` and `"FU23"` DAC widgets that toggle SDCA mute controls on power events. Firmware is named from PCI subsystem ID plus SoundWire link/unique ID when a PCI parent exists, otherwise `tas2783-<link>-<unique>.bin`. Calibration can be imported from UEFI variables named `SmartAmpCalibrationData` or `CALI_DATA`.

## Risks
Firmware download is mandatory before playback, and `tas_sdw_hw_params()` fails if `fw_dl_success` is false. Firmware parsing assumes the header size and chunk lengths are coherent; bad lengths can abort initialization. Calibration data is treated as u32 words and must match magic number, speaker count, calculated size, CRC, and SoundWire unique ID. Runtime resume waits for SoundWire initialization after unattached events, so bus attach timing can surface as `-ETIMEDOUT`. Register access depends on the large `tas2783_sdca_mbq_size()` allowlist; missing a register there can make it unreadable through regmap.

## Test/Build Signals
Build with SoundWire, SDCA, EFI, and ASoC support enabled. Runtime success signals include SoundWire property read success, component registration, status transition to attached, successful firmware request/download, `hw_init` becoming true, optional SDCA function initialization, and playback stream setup adding/removing the slave. Negative coverage should exercise missing firmware, malformed firmware size/header/chunks, absent or CRC-bad UEFI calibration, unattached/resume timeout, unsupported SDCA function parse failures, and explicit port prepare/deprepare on simple channel prepare state machines.
