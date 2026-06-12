# Research: sources/linux/sound/soc/codecs/wsa883x.c

## Purpose
This file implements the Qualcomm WSA883x SoundWire smart speaker codec driver. It exposes a single playback DAI named `SPKR`, controls a SoundWire PDM sink, programs the amplifier/register defaults, manages speaker/receiver operating modes, and optionally publishes a hwmon temperature input derived from on-chip TSADC and OTP calibration values.

## Important APIs and Data Structures
`struct wsa883x_priv` is the main per-device state: regmap, SoundWire slave/runtime/configuration, port enable/prepared arrays, reset GPIO/reset-control handles, regulator, DAPM speaker state, mutex-protected temperature cache, and mode/offset fields.

The SoundWire integration is described by `wsa_sink_dpn_prop[]`, `wsa883x_pconfig[]`, `wsa883x_slave_ops`, and `wsa883x_swr_id[]`. ALSA integration is handled by `wsa883x_component_drv`, `wsa883x_dais[]`, `wsa883x_dai_ops`, DAPM widgets/routes, and controls such as `PA Volume`, `WSA MODE`, `COMP Offset`, and per-port switches.

The regmap layer uses `wsa883x_regmap_config`, a large `wsa883x_defaults[]` table, and register classification helpers for read-only, writeable, and volatile registers. `reg_init[]` contains the runtime initialization sequence applied after SoundWire attachment.

## Control Flow
Probe allocates state, enables `vdd`, obtains either a reset-control or legacy `powerdown` GPIO, fills SoundWire stream parameters, reads optional `qcom,port-mapping`, advertises SoundWire sink port properties, deasserts reset, creates an SDW regmap, optionally registers hwmon, enables runtime PM, and registers the ASoC component and DAI.

SoundWire `update_status` resets `hw_init` on detach and calls `wsa883x_init()` after the slave is attached with a valid device number. Initialization reads OTP variant and chip version, applies `reg_init[]`, selects the default compander offset, and marks hardware initialized.

During `hw_params`, enabled port controls are converted into an active `sdw_port_config` list and passed to `sdw_stream_add_slave()`. `hw_free` removes the slave from the SoundWire stream. `set_stream` stores the SoundWire runtime pointer supplied by the machine/controller path. Mute/unmute toggles DRE gain and global PA enable bits.

DAPM speaker events mark `pa_on`, adjust receiver versus speaker path settings, configure VBAT filtering/PDM watchdog, and disable those pieces during power-down. Temperature reads avoid live TSADC access while the PA is on, otherwise runtime-resume the device, bypass selected PA FSM blocks, read ADC and OTP trim values, validate the computed temperature range, and autosuspend.

## Dependencies
The driver depends on Linux SoundWire, ASoC core, regmap, regulator, reset, GPIO consumer, runtime PM, and optional hwmon. It expects Qualcomm WSA883x register semantics and SoundWire enumeration. Device tree may provide `qcom,port-mapping`, `vdd`, reset, or legacy `powerdown` resources.

## Integration Points
It binds as an `sdw_driver` named `wsa883x-codec` with `SDW_SLAVE_ENTRY(0x0217, 0x0202, 0)`. Machine drivers use the `SPKR` DAI and can toggle ALSA controls to select DAC/COMP/BOOST/VISENSE SoundWire ports before stream setup. Runtime PM integration is through regcache cache-only/dirty state on suspend and regcache sync on resume.

## Risks
No active port count validation is visible before `sdw_stream_add_slave()`, so a stream can depend on mixer control state. Temperature reporting intentionally ignores several regmap read/write failures and returns cached data while the PA is active. Reset handling supports shared reset-controls but has a legacy GPIO fallback with different sharing semantics. Register defaults and init sequences are hardware-specific; incorrect variants or SoundWire attach timing can leave the device uninitialized until a later status callback.

## Test and Build Signals
Build coverage comes from compiling the codec with SoundWire, ASoC, regmap, regulator, reset, GPIO, PM runtime, and optional hwmon enabled. Useful runtime signals are successful SDW probe/attach, component registration, `SPKR Playback` stream startup/teardown, mute transitions, ALSA control changes affecting active SoundWire ports, and valid `hwmon` `temp_input` reads when the PA is off.
