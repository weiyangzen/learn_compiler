# Research: sources/linux/sound/soc/codecs/wsa884x.c

## Purpose
This file implements the Qualcomm WSA884x SoundWire smart speaker codec driver. It is structurally similar to the WSA883x driver but supports the WSA884x register map, two named supplies, more SoundWire sink ports, gain/current-limit tuning, cache-only startup until SoundWire enumeration, and optional hwmon temperature reporting.

## Important APIs and Data Structures
`struct wsa884x_priv` stores regmap, device, bulk regulators, SoundWire slave/runtime/configuration, port arrays, reset resources, mode state, hardware initialization state, and speaker-protection temperature state guarded by `sp_lock`.

SoundWire port layout is encoded by `enum wsa884x_port_ids`, `wsa884x_sink_dpn_prop[]`, and `wsa884x_pconfig[]`. The ASoC surface is `wsa884x_component_drv`, `wsa884x_dais[]`, `wsa884x_dai_ops`, DAPM widgets/routes, and controls for `PA Volume`, `WSA MODE`, and six SoundWire port switches: DAC, COMP, BOOST, PBR, VISENSE, and CPS.

The regmap surface consists of many register definitions, `wsa884x_defaults[]`, read-only/writeable/volatile helpers, `wsa884x_regmap_config`, and `wsa884x_reg_init[]`. Gain policy is centralized in `wsa884x_set_gain_parameters()` using enums for PA gain, ISENSE gain, VSENSE gain, and compander offsets.

## Control Flow
Probe allocates state, initializes the speaker mutex, obtains and enables `vdd-io` and `vdd-1p8`, registers a managed regulator-disable action, obtains reset resources, initializes default SoundWire stream fields, reads optional `qcom,port-mapping`, advertises sink port capabilities, deasserts reset, registers the SDW regmap, starts the regmap in cache-only mode, optionally registers hwmon, enables runtime PM, and registers the ASoC component/DAI.

SoundWire `update_status` marks the regmap cache dirty and hardware uninitialized when detached. On first attached status, it disables cache-only mode, syncs the cache, applies `wsa884x_reg_init[]`, programs write-only control settings based on OTP variant, applies speaker/receiver gain parameters, and marks the hardware initialized.

At PCM setup, `wsa884x_hw_params()` builds the active port list from mixer-controlled booleans, sets the SoundWire frame rate from `params_rate()`, and calls `sdw_stream_add_slave()`. `hw_free` removes the slave, while `set_stream` stores the runtime pointer from the SoundWire/ASoC path. Mute toggles CSR gain and global PA enable.

DAPM `SPKR` events mark PA state, apply post-power-up gain/path/current-limit settings, enable or disable the PDM watchdog, and maintain the cached PA-on state for temperature reads. Temperature reads resume the device when needed, force TSADC-related bypasses, read OTP and measured values, compute a two-point calibrated temperature, validate it against thresholds, and release runtime PM.

## Dependencies
The driver depends on SoundWire, ASoC, regmap, regulator bulk APIs, reset, GPIO consumer APIs, runtime PM, bitfield helpers, mutex cleanup guards, and optional hwmon. It expects DT or firmware resources for `vdd-io`, `vdd-1p8`, reset or `powerdown`, and optional `qcom,port-mapping`.

## Integration Points
It registers as an `sdw_driver` named `wsa884x-codec` and matches `SDW_SLAVE_ENTRY(0x0217, 0x204, 0)`. Machine drivers interact through the `SPKR` DAI and ALSA controls. Runtime PM and SoundWire status callbacks cooperate through regcache cache-only and sync state, making SoundWire attach order a key integration detail.

## Risks
The initial cache-only regmap state means attach/status callbacks are required before hardware writes become real. Mixer-selected active ports directly determine `sdw_stream_add_slave()` configuration, so bad control combinations can affect stream setup. Temperature reads deliberately tolerate intermediate register I/O failures and reject only implausible computed values. The legacy GPIO reset path is less robust for shared reset lines than reset-control. Register programming is highly hardware-specific, including write-only control values and variant-dependent PA gain.

## Test and Build Signals
Build signals include successful compilation with SoundWire, ASoC, regmap, regulators, GPIO/reset, PM runtime, and hwmon. Runtime validation should show successful SDW bind/attach, regcache sync on attach, component registration, working `SPKR Playback`, correct mute/unmute PA transitions, ALSA port controls affecting stream configuration, and plausible hwmon temperature values while the PA is off.
