# Research: sources/linux/sound/soc/codecs/rt1308-sdw.c

## Purpose

`rt1308-sdw.c` is the SoundWire transport variant of the Realtek RT1308 ASoC amplifier driver. It registers an SDW slave driver and an ASoC component for DP1 playback, initializes the amplifier when the SoundWire device becomes attached, applies optional BQ tuning from device properties, and coordinates regmap caching with runtime/system PM.

## Important APIs and Data Structures

- `rt1308_sdw_regmap` defines 32-bit register addresses, 8-bit values, maple cache, default values from `rt1308-sdw.h`, and readable/volatile register filters.
- `struct rt1308_sdw_priv` carries component, regmap, `sdw_slave`, bus params, init flags, TDM slot state, hardware version, and optional `realtek,bq-params`.
- `rt1308_slave_ops` provides SoundWire `read_prop`, `interrupt_callback`, `update_status`, and `bus_config` callbacks.
- `soc_component_sdw_rt1308`, `rt1308_sdw_dai`, and `rt1308_aif_dai_ops` expose the ASoC component controls, DAPM graph, and DAI operations.
- User controls include RX channel selection and DAPM DAC switches backed by RT1308 SDW-offset registers.

## Control Flow

Probe creates a SoundWire regmap with `devm_regmap_init_sdw()` and calls `rt1308_sdw_init()`. Initialization allocates private state, puts the regmap in cache-only mode, registers the component/DAI, and enables autosuspend without marking the device active until SoundWire enumeration reports the slave attached.

`rt1308_read_prop()` advertises paging, invalid-initial-parity quirks, sink port 1, clock-stop timeout, and simple channel prepare state. `rt1308_update_status()` clears `hw_init` on detach and invokes `rt1308_io_init()` on attach. `rt1308_io_init()` exits cache-only mode, optionally bypasses cache for reinitialization, marks runtime PM active on first enumeration, resets the device, reads hardware version, writes the preset register sequence, applies BQ parameters, stores the hibernation flag, and then marks hardware initialized. `rt1308_bus_config()` derives the RT1308 clock selector from the SoundWire data rate and writes it to registers `0xe0` and `0xf0`.

Playback setup uses `set_stream()` to store the SDW stream pointer, optional `set_tdm_slot()` to constrain receive channel mask/slot count, and `hw_params()` to map PCM parameters to SoundWire stream/port config on DP1. `hw_free()` removes the slave from the SDW stream. The DAPM class-D event powers the amplifier, waits for power stabilization, and reads calibration efuse values during POST_PMU.

## Dependencies

This file depends on Linux SoundWire core, SDW regmap helpers, runtime PM, ASoC DAI/DAPM/control helpers, and shared RT1308 register definitions from `rt1308.h` plus SDW defaults/state from `rt1308-sdw.h`.

## Integration Points

- Matched by `SDW_SLAVE_ENTRY_EXT(0x025d, 0x1308, 0x2, 0, 0)` and registered as driver `"rt1308"`.
- Machine drivers bind to DAI `"rt1308-aif"` with playback stream `"DP1 Playback"`.
- Device properties `realtek,bq-params-cnt` and `realtek,bq-params` can inject coefficient writes after initialization.
- SoundWire bus configuration and attach/detach events are the real hardware initialization trigger, not component probe alone.

## Risks

- `rt1308_clock_config()` accepts only known half data-rate frequencies; unsupported SoundWire clocking returns `-EINVAL`.
- BQ parameters are consumed in triples without validating that `bq_params_cnt` is a multiple of three.
- Initialization relies on fixed undocumented register writes and sleep delays; sequencing changes can affect amplifier power-up and calibration.
- `set_tdm_slot()` rejects TX masks and more than two slots, so machine drivers must provide only the DP1 playback topology this driver expects.
- Resume waits up to 5 seconds for SoundWire initialization after unattach; failure leaves regcache unsynced and returns `-ETIMEDOUT`.

## Test and Build Signals

- Build coverage requires SoundWire, regmap, PM, and ASoC support with `rt1308.h`/`rt1308-sdw.h`.
- Probe should create both SDW and ASoC devices, with actual register I/O deferred until `SDW_SLAVE_ATTACHED`.
- Runtime tests should cover attach, detach, resume after unattach, DP1 playback at 48 kHz, optional TDM slot masks, and invalid clock-rate rejection.
- Control tests should exercise RX channel selection, DAC DAPM switches, BQ property loading, and class-D POST_PMU calibration reads.
