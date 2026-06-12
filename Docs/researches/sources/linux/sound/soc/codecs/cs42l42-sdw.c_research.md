# Research: sources/linux/sound/soc/codecs/cs42l42-sdw.c

## Purpose

`cs42l42-sdw.c` is the SoundWire bus binding for the Cirrus Logic CS42L42 ASoC codec. It adapts the common CS42L42 codec implementation from `cs42l42.c` to SoundWire enumeration, SoundWire register access, SoundWire DAI stream setup, port preparation, runtime PM, and system resume behavior.

## Important APIs and Data Structures

- `cs42l42_sdw_driver` is the `struct sdw_driver` registered by `module_sdw_driver()`.
- `cs42l42_sdw_dai` is the SoundWire-specific `snd_soc_dai_driver`; it exposes one playback stream and one mono capture stream with 8 kHz to 96 kHz rates and 16/24/32-bit formats.
- `cs42l42_sdw_dai_ops` wires startup, shutdown, hw_params, prepare, hw_free, mute, and SoundWire stream assignment into ASoC.
- `cs42l42_sdw_ops` supplies SoundWire slave callbacks for properties, attach status, bus clock configuration, and port preparation.
- `cs42l42_sdw_read()` and `cs42l42_sdw_write()` are custom regmap bus operations because CS42L42 register addresses are offset by `CS42L42_SDW_ADDR_OFFSET` over SoundWire and reads can complete late through `MEM_ACCESS_STATUS` and `MEM_READ_DATA`.
- `cs42l42_sdw_pm` combines generic CS42L42 system suspend with SoundWire-specific resume and runtime PM callbacks.

## Control Flow

Probe allocates `struct cs42l42_private`, discovers an optional GPIO-backed IRQ through ACPI or OF, clones the common `cs42l42_regmap`, replaces its low-level accessors with SoundWire read/write callbacks, starts the regmap in cache-only mode, clones the common component driver to replace DAPM routes with SoundWire routes, initializes runtime PM, and calls `cs42l42_common_probe()`.

The codec is not initialized immediately at probe. `cs42l42_sdw_update_status()` waits for a real `SDW_SLAVE_ATTACHED` notification, ignoring stale attach events until the first reset-induced unattached notification if a reset GPIO is present. On first attach, `cs42l42_sdw_init()` disables cache-only mode, calls `cs42l42_init()`, syncs cached writes, and disables conditional internal clock-stop logic.

PCM setup flows through `cs42l42_sdw_dai_hw_params()`, which converts ALSA params to SoundWire stream and port configs, selects DP2 for playback or DP1 for capture, adds the slave to the SoundWire stream, records the sample rate, and configures the SRC. `prepare()` waits until both SoundWire bus clock and sample rate are known, then calls the common PLL configurator. `hw_free()` removes the SoundWire stream and clears the cached sample rate.

Port preparation powers HP or ADC blocks up before channel prep and powers them down after deprep. Bus configuration records `sclk` as half of `curr_dr_freq` and rejects clock changes while audio is active.

Runtime suspend switches the regmap to cache-only after initialization. Runtime resume handles SoundWire unattach recovery, disables cache-only mode, syncs `MIC_DET_CTL1` first for the VP power domain, then syncs the whole cache. System resume powers the common codec back up, waits for reattach if needed, and restores registers through `cs42l42_resume_restore()`.

## Dependencies

This file depends on Linux SoundWire core APIs, ASoC DAI/component APIs, regmap, runtime PM, ACPI/OF IRQ helpers, and the common CS42L42 exports from `cs42l42.h`/`cs42l42.c`. It imports the `SND_SOC_CS42L42_CORE` namespace.

## Integration Points

- Calls common CS42L42 APIs: `cs42l42_common_probe()`, `cs42l42_init()`, `cs42l42_common_remove()`, `cs42l42_suspend()`, `cs42l42_resume()`, `cs42l42_resume_restore()`, `cs42l42_pll_config()`, `cs42l42_src_config()`, and `cs42l42_mute_stream()`.
- Supplies bus-specific DAPM routes that connect ASoC `Playback` and `Capture` widgets to the common codec widgets.
- Integrates with SoundWire stream lifecycle through `sdw_stream_add_slave()` and `sdw_stream_remove_slave()`.
- Uses `snd_soc_dai_dma_data_set()` to receive the SoundWire stream object from machine/link code.

## Risks

- The attach/unattach synchronization is subtle: incorrect handling can initialize against a stale SoundWire enumeration or leave reset asserted indefinitely.
- Delayed SoundWire reads require polling `MEM_ACCESS_STATUS`; timeout or status-bit mistakes will break regmap access globally.
- `cs42l42_sdw_handle_unattach()` has a branch in runtime resume that checks `ret > 0`, but the helper returns `0` or a negative error in the visible code, so debounce waiting after a successful reattach path may be unreachable.
- SoundWire clock changes are rejected during active streams because the device cannot switch `SWIRE_CLK` glitchlessly; machine drivers must not request incompatible bus changes mid-stream.
- Register cache ordering is important for VP-domain registers, especially `MIC_DET_CTL1`.

## Test and Build Signals

- Build coverage requires `CONFIG_SND_SOC_CS42L42_SDW` plus the common CS42L42 codec object and SoundWire core.
- Probe-time signals include successful regmap allocation, SoundWire attach logging, and the common CS42L42 device ID/revision message from `cs42l42_init()`.
- Audio-path testing should exercise playback DP2, capture DP1, stream add/remove, `prepare()` PLL programming, and bus clock changes with active and inactive streams.
- PM testing should cover runtime suspend/resume, system suspend/resume, reset GPIO attach synchronization, and SoundWire manager unattach recovery.
