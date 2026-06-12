# Research: sources/linux/sound/soc/codecs/rt1318-sdw.c

## Purpose

`rt1318-sdw.c` is the SoundWire SDCA ASoC driver for the Realtek RT1318 smart amplifier. It initializes the amplifier on SoundWire attach, exposes DP1 playback and DP2 feedback capture, supports multiple sample rates, manages SDCA power state for the amplifier entity, and publishes a compact set of channel-routing and DAPM controls.

## Important APIs and Data Structures

- `rt1318_blind_write[]` is the fixed initialization sequence for clocking, DSP/protection, calibration, and speaker-protection registers.
- `rt1318_reg_defaults[]` seeds the SDW regmap cache.
- `rt1318_sdw_regmap` defines readable/volatile access, 32-bit register addresses, 8-bit values, max register, and maple cache.
- `struct rt1318_sdw_priv` stores component, regmap, SoundWire slave, bus params, and init flags.
- `rt1318_slave_ops` provides `read_prop` and `update_status`.
- `rt1318_sdw_dai` exposes `"rt1318-aif"` with DP1 playback and DP2 capture.

## Control Flow

Probe creates the SoundWire regmap and calls `rt1318_sdw_init()`, which allocates state, starts regcache in cache-only mode, registers the component/DAI, and enables runtime PM autosuspend. `rt1318_read_prop()` advertises source port 2, sink port 1, paging, simple channel preparation, and invalid-initial-parity handling.

When the slave status changes to attached, `rt1318_update_status()` invokes `rt1318_io_init()`. Hardware init disables cache-only mode, optionally bypasses cache during reinit, marks runtime PM active on first enumeration, applies `rt1318_blind_write[]`, marks cache dirty after reinit, and sets `first_hw_init`/`hw_init`.

`rt1318_sdw_hw_params()` builds SoundWire stream and port config manually. Playback uses RX direction on port 1; capture uses TX direction on port 2. It sets channel mask from channel count, adds the slave to the stream, then writes the SDCA CS21 sample-frequency index for rates 16, 32, 44.1, 48, 96, and 192 kHz. DAPM POST_PMU/PRE_PMD transitions PDE23 between PS0 and PS3 for the class-D output.

## Dependencies

The driver depends on SoundWire, SDW regmap helpers, runtime PM, ASoC controls/DAPM/DAI helpers, DMI/firmware headers, and SDCA definitions from `rt1318-sdw.h`.

## Integration Points

- SoundWire ID is `SDW_SLAVE_ENTRY_EXT(0x025d, 0x1318, 0x3, 0x1, 0)` with driver name `"rt1318-sdca"`.
- Machine drivers use DAI `"rt1318-aif"` and stream names `"DP1 Playback"` / `"DP2 Capture"`.
- DAPM routes connect `DP1RX` through `DAC` and `CLASS D` to `SPOL`/`SPOR`, and `FB Gen` through `FB Data` to `DP2TX`.
- RX channel selection is exposed through the PPU/UDMPU SDCA control named in the header.

## Risks

- The register preset is large and undocumented; sequencing or cache behavior changes can break attach-time initialization.
- Sample-rate support is explicit; any other rate returns `-EINVAL` after the stream has already been added.
- Channel mask is computed as `(1 << channels) - 1`, so unexpected channel counts beyond the DAI limits would produce broader masks.
- Resume depends on SoundWire reinitialization completing within 5 seconds after unattach.

## Test and Build Signals

- Build should cover SoundWire SDCA, regmap, runtime PM, and ASoC.
- Runtime tests should cover attach/detach, all supported sample rates, DP1 playback, DP2 feedback capture, and `hw_free()` cleanup.
- Control tests should exercise RX channel selection and DAC DAPM mute switches.
- PM tests should validate cache-only suspend and regcache sync after resume.
