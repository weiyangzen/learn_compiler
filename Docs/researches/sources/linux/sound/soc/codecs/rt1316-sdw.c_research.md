# Research: sources/linux/sound/soc/codecs/rt1316-sdw.c

## Purpose

`rt1316-sdw.c` is the SoundWire SDCA ASoC driver for the Realtek RT1316 smart amplifier. It exposes DP1 playback and DP2 IV-sense capture, initializes the device on SoundWire attach with a blind-write preset, manages SDCA power entities through DAPM events, and provides controls for channel routing, bypass, IV tags, mixers, and DAC volume behavior.

## Important APIs and Data Structures

- `rt1316_reg_defaults[]` seeds the SDW regmap with vendor and SDCA control defaults.
- `rt1316_blind_write[]` is the fixed hardware initialization sequence, including SDCA bypass and IV-sense setup.
- `rt1316_sdw_regmap` uses 32-bit SDCA/SoundWire addresses, 8-bit values, maple cache, and readable/volatile filters.
- `struct rt1316_sdw_priv` stores component, regmap, `sdw_slave`, bus params, init flags, and optional BQ tuning data.
- `rt1316_slave_ops` provides `read_prop` and `update_status`.
- `rt1316_snd_controls`, DAPM widgets, DAPM routes, and `rt1316_sdw_dai` define the ALSA-visible control and stream topology.

## Control Flow

Probe creates an SDW regmap and calls `rt1316_sdw_init()`, which allocates state, enables cache-only mode, registers the component/DAI, and enables runtime autosuspend. The device remains runtime-suspended until SoundWire attach.

`rt1316_read_prop()` advertises source port 2, sink port 1, paging, invalid-initial-parity quirk, and simple channel preparation. `rt1316_update_status()` resets `hw_init` on detach and calls `rt1316_io_init()` on attach. `rt1316_io_init()` leaves cache-only mode, optionally bypasses cache, marks runtime PM active on first enumeration, issues a software reset at `0xc000`, applies `rt1316_blind_write[]`, and marks hardware initialized.

DAPM POST_PMU/PRE_PMD events toggle SDCA power state for amplifier PDE23/PDE27/PDE22 and IV-sense PDE24. `hw_params()` maps PCM parameters into SoundWire stream config and selects port 1 for playback or port 2 for capture. `hw_free()` removes the slave from the stream.

## Dependencies

The driver depends on Linux SoundWire core, SDW regmap helpers, runtime PM, ASoC controls/DAPM/DAI helpers, and RT1316 SDCA entity/control definitions from `rt1316-sdw.h`.

## Integration Points

- SoundWire ID is `SDW_SLAVE_ENTRY_EXT(0x025d, 0x1316, 0x3, 0x1, 0)` and driver name is `"rt1316-sdca"`.
- Machine drivers bind DAI `"rt1316-aif"` with `"DP1 Playback"` and `"DP2 Capture"`.
- Device properties `realtek,bq-params-cnt` and `realtek,bq-params` can provide additional coefficient writes after component probe.
- SDCA controls use `SDW_SDCA_CTL()` addresses for FU mute, XU bypass, UDMPU cluster routing, and PDE power state.

## Risks

- BQ parameter count is not checked for triple alignment before register/data writes.
- The blind-write initialization sequence is opaque and hardware-order dependent.
- Capture and playback both rely on one DAI; incorrect stream direction or port assignment in a machine driver can fail stream setup.
- Runtime PM resume must wait for SoundWire initialization after unattach; timeout returns `-ETIMEDOUT` and logs bus ping status.

## Test and Build Signals

- Build coverage requires SoundWire SDCA helpers, regmap, runtime PM, and ASoC.
- Runtime tests should cover attach/detach, 48 kHz playback on DP1, 48 kHz IV capture on DP2, and stream removal.
- Control tests should exercise RX channel select, XU24 bypass, IV tag controls, IV mixers, DAC output volume control, and DAPM power transitions.
- PM tests should verify regcache cache-only/sync behavior and successful resume after slave re-enumeration.
