# Research: sources/linux/sound/soc/codecs/wsa881x.c

## Purpose

`wsa881x.c` implements an ALSA SoC codec driver for Qualcomm WSA881x SoundWire speaker amplifiers. It manages SoundWire slave setup, regmap defaults and patches, runtime PM with shutdown GPIO control, PA gain sequencing, DAPM speaker power events, optional V/I sense paths, SoundWire port selection, and a mono 48 kHz playback DAI.

## Important APIs/Data Structures

- Register defines cover WSA881x digital and analogue address spaces, interrupt/status registers, speaker driver controls, boost controls, OTP registers, and protection front-end controls.
- `wsa881x_defaults`, `wsa881x_rev_2_0`, `wsa881x_pre_pmu_pa_2_0`, and `wsa881x_vi_txfe_en_2_0` define reset defaults and hardware-recommended register sequences.
- `wsa881x_regmap_config` configures 32-bit register addresses, 8-bit values, maple cache, readable registers, volatile registers, and native endianness.
- `enum wsa_port_ids`, `wsa_sink_dpn_prop`, and `wsa881x_pconfig` describe four SoundWire sink ports: DAC, COMP, BOOST, and VISENSE.
- `struct wsa881x_priv` stores regmap, device/slave pointers, SoundWire stream config/runtime, selected port configs, shutdown GPIO state, active port count, hardware init state, and per-port prepared/enabled booleans.
- `wsa881x_snd_controls`, `wsa881x_dapm_widgets`, `wsa881x_audio_map`, and `wsa881x_dais` expose ALSA controls, DAPM power graph, and the `SPKR` playback DAI.

## Control Flow

- SoundWire probe allocates private state, obtains optional `powerdown` GPIO, applies the backward-compatibility active-low inversion rule, initializes SoundWire slave properties, powers the device out of shutdown, creates a SoundWire regmap, enables runtime PM, and registers the ASoC component/DAI.
- SoundWire status callback clears `hw_init` when unattached and runs `wsa881x_init()` when attached with a valid device number.
- `wsa881x_init()` applies revision 2.0 patches, enables SoundWire reset output, releases analogue/digital reset, programs speaker/boost/protection settings, conditionally adjusts boost preset from OTP, and marks hardware initialized.
- User port switches update `port_enable[]`; the BOOST switch also enables/disables boost with the required delay.
- `wsa881x_hw_params()` collects enabled ports into the active port config array and adds the slave to the SoundWire stream; `hw_free()` removes it.
- DAPM speaker PA events enable over-current protection and pre-PMU PA settings, force register-controlled gain, enable VISENSE TXFE/ADC after power-up when the VISENSE port is prepared, and disable VISENSE plus hold OCP after power-down.
- Runtime suspend asserts the shutdown GPIO, switches regmap to cache-only, and marks cache dirty; runtime resume deasserts shutdown, waits for SoundWire initialization completion, exits cache-only mode, and syncs regcache.

## Dependencies

- Linux SoundWire core, register definitions, slave driver model, stream APIs, and SoundWire regmap support.
- ALSA SoC component, DAI, DAPM, control, TLV, and mute APIs.
- Runtime PM, GPIO descriptor APIs, regmap, and module driver macros.

## Integration Points

- SoundWire IDs are `0x0217:0x2010` and `0x0217:0x2110`.
- The driver name is `wsa881x-codec`; the component name is `WSA881x`; the DAI name is `SPKR`.
- Machine drivers can select SoundWire data ports through ALSA controls `DAC Switch`, `COMP Switch`, `BOOST Switch`, and `VISENSE Switch`.
- The DAI accepts 48 kHz, 16-bit, mono playback and attaches to the SoundWire stream provided by `.set_stream`.
- DAPM endpoint names include `IN`, `RDAC`, `SPKR PGA`, and `SPKR`.

## Risks

- Shutdown GPIO polarity is intentionally inverted for backward compatibility; unusual DT flag combinations can still behave incorrectly.
- PA gain must be stepped with delays, so direct register writes outside `wsa881x_put_pa_gain()` risk violating hardware sequencing.
- SoundWire port indexes use `prepare_ch->num - 1`; invalid port numbers from the bus layer would index outside the per-port arrays.
- Runtime resume depends on `initialization_complete` within `WSA881X_PROBE_TIMEOUT`; failure leaves the device shut down and returns `-ETIMEDOUT`.
- `wsa881x_hw_params()` only adds enabled ports; userspace or machine policy must enable the required port switches before stream start.
- Hardware initialization is triggered by SoundWire attach status, not by component probe, so regmap writes before attachment may rely on cache behavior.

## Test/Build Signals

- Build signal requires SoundWire, regmap SoundWire, GPIO descriptor, runtime PM, and ALSA SoC support.
- Probe validation should show successful shutdown GPIO handling, regmap initialization, runtime PM enablement, and component/DAI registration.
- Runtime validation should cover SoundWire attach/detach, regcache suspend/resume, stream add/remove with different port switch combinations, digital mute, boost control, VISENSE prepared path, and speaker PA DAPM sequencing.
- Hardware tests should verify no timeout on resume, no OCP errors after PA events, and correct 48 kHz mono playback over the selected SoundWire DAC port.
