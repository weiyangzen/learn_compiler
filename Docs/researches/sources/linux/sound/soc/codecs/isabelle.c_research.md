# Research: sources/linux/sound/soc/codecs/isabelle.c

## Purpose
`isabelle.c` is an ASoC I2C codec driver for the TI Isabelle low-power audio codec. It exposes multiple playback DAIs, one capture DAI, a large DAPM routing graph for microphones, sidetone, DPGAs, DACs, headset/handsfree/earpiece/line outputs, mixer controls, rate/format programming, soft-ramp mutes, and chip bias control through an 8-bit regmap.

## Important APIs and Data Structures
- `isabelle_reg_defs[]` provides default register values for `REGCACHE_RBTREE`.
- Mixer/mux enums select RX sources, TX input sources, analog microphone inputs, and sidetone paths.
- `isabelle_snd_controls[]` contains volume, noise-gate, filter bypass/enable, interface stream switches, and DMIC controls.
- `isabelle_dapm_widgets[]` and `isabelle_intercon[]` model the full capture/playback topology from physical pins through ADCs, AIFs, RX mixers, DPGAs, DACs, output drivers, and outputs.
- `isabelle_hw_params()` programs sample-rate code and 20/32-bit AIF length. `isabelle_set_dai_fmt()` programs codec master/slave and I2S/left-justified/PDM interface mode.
- Four DAI ops instances provide output-specific mute callbacks for headset, handsfree, and lineout playback, while uplink capture has no mute callback.

## Control Flow
I2C probe initializes the regmap, stores it as client data, and registers the component with four DAIs: `"isabelle-dl1"`, `"isabelle-dl2"`, `"isabelle-lineout"`, and `"isabelle-ul"`. Bias transitions set or clear `ISABELLE_CHIP_EN` in standby/off. When a PCM stream configures parameters, `hw_params` validates the requested rate and width, writes `ISABELLE_FS_RATE_CFG_REG`, and updates AIF length in `ISABELLE_INTF_CFG_REG`. Format setup updates master/slave and mode bits. Playback mute callbacks set the soft-ramp mute bit for the DAC group associated with each output.

DAPM routes decide the active power and signal path: capture can come from analog mics, line inputs, or DMIC; playback can flow from interface downlink lanes through RX mixers and DPGAs to DACs and then headset, handsfree, earpiece, or line outputs.

## Dependencies
The driver depends on I2C, regmap, ASoC component/DAI/DAPM/control APIs, ALSA PCM params, TLV helpers, and `isabelle.h` register definitions. It includes jack and delay headers, although jack-specific behavior is not implemented in this file.

## Integration Points
Boards instantiate an I2C device with ID `"isabelle"` and connect machine-driver links to the specific downlink/uplink DAIs needed. User space sees a broad ALSA mixer surface for routing and gains. DAPM pin names such as `MAINMIC`, `HSMIC`, `HSOL`, `HFL`, and `LINEOUT1` are the board-level integration vocabulary.

## Risks
The routing graph is large and some control names overlap similar register bits, so board/mixer policy mistakes can leave valid streams silent. Only 20-bit and 32-bit sample widths are accepted despite rates covering 8-48 kHz. The regmap marks all registers up to `ISABELLE_MAX_REGISTER` as potentially accessible with defaults only through 0x63, so future register additions must be checked against real hardware behavior. There is no OF match table in this file, only I2C ID matching.

## Test and Build Signals
Build validates the I2C/regmap/ASoC declarations and the header constants. Runtime signals include successful component registration with four DAIs, `ISABELLE_CHIP_EN` toggling on bias changes, accepted 8-48 kHz streams at S20_3LE or S32_LE, mute bits changing per playback DAI, and DAPM routes powering expected output drivers and capture paths.
