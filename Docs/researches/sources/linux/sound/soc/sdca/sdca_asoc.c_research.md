# Research: sources/linux/sound/soc/sdca/sdca_asoc.c

## Purpose
This file converts parsed SDCA function descriptions into ASoC component data. It generates DAPM widgets/routes, ALSA mixer controls, DAI drivers, PCM constraints, SoundWire port selection, and SDCA control writes for `hw_params`.

## Important APIs/Data Structures
Major exported APIs are `sdca_asoc_count_component()`, `sdca_asoc_populate_dapm()`, `sdca_asoc_populate_controls()`, `sdca_asoc_populate_dais()`, `sdca_asoc_populate_component()`, `sdca_asoc_set_constraints()`, `sdca_asoc_free_constraints()`, `sdca_asoc_get_port()`, and `sdca_asoc_hw_params()`. It builds `snd_soc_dapm_widget`, `snd_soc_dapm_route`, `snd_kcontrol_new`, `soc_enum`, `soc_mixer_control`, and `snd_soc_dai_driver` objects from SDCA entities and controls.

## Control Flow
Population starts by counting widgets/routes/controls/DAIs, allocates arrays, early-parses group entities so selector controls can reference them, then maps entity types to DAPM constructs. IT/OT dataports become AIF widgets and DAIs; non-dataport terminals become pin controls. PDEs become supplies that poll actual power state after requested-state changes. SUs become DAPM muxes, MUs become mixers, CS entities become supplies, and unsupported clock selectors are treated as supplies with a warning. Control generation exports user/application-layer controls, handles volatile PM resume around reads/writes, and special-cases Q7.8 dB volume TLV handling. Runtime helpers set channel constraints, resolve SoundWire port numbers, and write cluster, clock, and usage controls during `hw_params`.

## Dependencies
The file depends on parsed SDCA metadata from `sdca_functions.c`, SDCA register macros, regmap, runtime PM, ASoC DAPM/control/DAI APIs, PCM params, SoundWire constants, and TLV helpers.

## Integration Points
`sdca_class_function.c` calls this file to build component drivers and to service DAI ops. Jack handling depends on GE detected/selected mode controls generated here. Regmap access goes through the function regmap built by the class-function driver.

## Risks
There are explicit FIXME limits: only simple linear Q7.8 ranges and a single unshared dataport are supported. Route/control counts must exactly match population behavior. `sdca_asoc_set_constraints()` allocates with `kzalloc_obj()` and stores state in `dai->priv`, so shutdown must always free it.

## Test/Build Signals
Runtime signals include generated DAPM topology, ALSA controls with correct access flags/TLVs, accepted channel constraints from clusters, correct port number selection, and successful `hw_params` writes for sample rate, width, and channels. Build requires ASoC, regmap, runtime PM, and SDCA helper symbols.
