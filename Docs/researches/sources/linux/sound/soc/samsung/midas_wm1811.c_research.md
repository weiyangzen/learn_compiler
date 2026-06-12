# Research: sources/linux/sound/soc/samsung/midas_wm1811.c

## Purpose
This machine driver supports Samsung Midas boards with a WM1811/WM8994-compatible codec, Samsung I2S, voice-call and Bluetooth external DAIs, GPIO/IIO headset detection, and DAPM-controlled FM/lineout routing.

## Important APIs/data structures
`struct midas_priv` stores optional GPIOs, ADC channel, current FLL1 rate, and per-card headset jack. Static zone arrays are populated from DT thresholds. `midas_ext_dai` provides "Voice call" and "Bluetooth" DAIs. `midas_dai` links WM8994 AIF1, voice, and BT paths. Important callbacks include `midas_start_fll1`, `midas_stop_fll1`, `midas_aif1_hw_params`, DAPM GPIO event handlers, `midas_set_bias_level`, and `midas_late_probe`.

## Control flow
Probe allocates private data, gets optional FM/lineout/headset GPIOs, optionally gets an IIO voltage channel and headset-key GPIO, reads headset thresholds, parses card name/routing, obtains CPU and codec phandles, assigns all DAI link CPU/platform/codec nodes, registers the local component, and registers the card. Late probe sets boot sysclk to MCLK2, then either uses WM8958 mic detection or GPIO/ADC jack detection with button zones. Playback `hw_params` starts FLL1 at a rate derived from sample rate; bias transitions start/stop FLL1.

## Dependencies
Dependencies include ASoC, DAPM, WM8994 APIs/registers, Samsung I2S clock IDs, GPIO descriptors, IIO voltage channels, OF properties, and input key codes.

## Integration points
The OF compatible is `samsung,midas-audio`. DAI links use DT phandles, while voice and Bluetooth DAIs are local component DAIs connected to WM8994 AIF2/AIF3.

## Risks
Threshold arrays are static globals mutated from DT, so multi-instance behavior is unsafe. The probe uses a static `dai_link` pointer variable unnecessarily. FLL1 clock transitions are stateful and shared by bias and stream setup. Optional GPIO paths significantly change jack-detection behavior.

## Test/build signals
Build requires `CONFIG_SND_SOC_SAMSUNG_MIDAS_WM1811`, Samsung I2S, WM8994, and IIO. Runtime signals include card registration, valid DT thresholds, headset/button classification, FLL1 start/stop around playback and bias, and working HiFi/voice/Bluetooth paths.
