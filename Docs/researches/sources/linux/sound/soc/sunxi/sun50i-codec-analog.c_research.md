# Research: sources/linux/sound/soc/sunxi/sun50i-codec-analog.c

## Purpose

This file implements the Allwinner A64 analog-control component for the internal codec. It exposes mixer, gain, output, microphone, line-in, headphone, earpiece, line-out, ADC, bias, and jack-detection controls through ALSA SoC component and DAPM definitions, using the shared ADDA PR regmap helper.

## Important APIs/data structures

- Register definitions cover A64 ADDA analog control offsets, including headphone, output mixers, earpiece, line-out, mic gain/boost, line-in gain, DAC/mixer enable, ADC mixer sources, ADC gain, bias, detection, and jack/mic control registers.
- `sun50i_a64_codec_mixer_controls` and `sun50i_codec_adc_mixer_controls` define DAPM mixer switches.
- TLV definitions model headphone, line-out, earpiece, microphone, ADC, and mixer gain scales.
- `sun50i_a64_codec_controls` exposes userspace mixer/gain controls.
- DAPM widgets model left/right DACs and ADCs, headphone/line-out/earpiece paths, mic amplifiers, bias supplies, line input, mixers, and ADC mixers.
- `sun50i_a64_codec_routes` connects DAC/ADC/mixer/input/output signal paths.
- `sun50i_codec_analog_cmpnt_drv` registers controls, widgets, routes, bias handling, and suspend-bias behavior.

## Control flow

Probe maps the MMIO resource, initializes the ADDA PR regmap with `sun8i_adda_pr_regmap_init()`, applies the optional `allwinner,internal-bias-resistor` property to the jack/mic control register, sets the mic-detection ADC sample interval, and registers the ALSA SoC component.

DAPM drives most runtime behavior. The `HBIAS` supply invokes `sun50i_codec_hbias_event()`, which mirrors DAPM power state into the microphone ADC enable bit. `sun50i_a64_codec_set_bias_level()` disables jack detect and mic ADC in OFF bias while gating the headphone amplifier clock, and in STANDBY ungates that clock and enables jack detection plus mic ADC when HBIAS is active.

## Dependencies

The driver depends on ALSA SoC component/DAPM/TLV APIs, platform-device and OF matching infrastructure, MMIO mapping, regmap, device properties, and the local `sun8i-adda-pr-regmap.h` helper.

## Integration points

- Device tree compatible `allwinner,sun50i-a64-codec-analog` selects this component.
- The optional `allwinner,internal-bias-resistor` property controls the internal jack/microphone bias resistor.
- Digital codec cards, such as those built by `sun4i-codec.c` for sun8i-style systems, can reference this component as an auxiliary analog-control device and route digital DAC/ADC widgets to these analog widgets.
- DAPM endpoint names such as `HP`, `LINEOUT`, `EARPIECE`, `MIC1`, `MIC2`, and `LINEIN` are user-visible integration names for card routing.

## Risks

- The analog component has no DAI of its own; it must be correctly linked by a card-level route to the digital codec component.
- Bias-level transitions directly manipulate jack-detect and mic-ADC bits; mistakes can increase power draw or break headset detection.
- The ADDA PR regmap helper abstracts byte-like analog register access; incorrect helper behavior would affect every control in this component.
- Many routes and controls are stereo-paired through left/right registers, so bit-position mistakes cause swapped or one-sided audio paths.
- The probe sets detection timing constants directly; board-specific needs may require different values not exposed here.

## Test/build signals

Build should succeed when `CONFIG_SND_SUN50I_CODEC_ANALOG` selects `SND_SUN8I_ADDA_PR_REGMAP`. Runtime signals include successful component probe, visible ALSA controls, DAPM path activation from DAC/ADC to HP/LINEOUT/EARPIECE and MIC/LINEIN inputs, correct bias-level behavior across suspend/off/standby, and jack/mic bias behavior matching the optional device-tree resistor property.
