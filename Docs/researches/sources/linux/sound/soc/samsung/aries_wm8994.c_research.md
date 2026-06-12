# Research: sources/linux/sound/soc/samsung/aries_wm8994.c

## Purpose
This machine driver wires Samsung Aries-family boards to a WM8994 codec, Samsung I2S, Bluetooth SCO, and a local voice-call component. It handles dock detection, headset detection via GPIO/IIO ADC, mic-bias regulators, FM-radio variant differences, modem and Bluetooth links, and WM8994 clock setup.

## Important APIs/data structures
`struct aries_wm8994_variant` stores modem DAI format and FM presence. `struct aries_wm8994_data` stores extcon, regulators, GPIO descriptors, ADC channel, and variant pointer. The driver defines `aries_dai` links for WM8994 AIF1, AIF2 baseband, and AIF3 Bluetooth, an `aries_component` with an external "Voice call" DAI, jack objects for dock/headset, and DAPM widgets/routes.

## Control flow
Probe validates OF, allocates private data, applies variant data, obtains regulators/GPIOs/extcon/ADC, parses card name and routing, fills codec/CPU OF nodes, registers the local component, and registers the card. `hw_params` programs WM8994 FLL1 from 24 MHz MCLK1 and switches sysclk to FLL1; `hw_free` returns to MCLK1 and stops FLL1. `late_probe` creates dock and headset jacks, registers extcon notification, sets initial dock state, adds ADC zones, requests the headset-detect IRQ, and registers the headset button GPIO. Headset detection enables micbias and earpath selection long enough to classify the jack by ADC.

## Dependencies
Dependencies include ASoC, WM8994 codec APIs, Samsung I2S DAI names, BT SCO PCM, extcon, regulators, GPIO descriptors, IIO voltage channels, input key codes, and OF child nodes named `cpu` and `codec`.

## Integration points
Compatible strings are `samsung,fascinate4g-wm8994` and `samsung,aries-wm8994`. The main DAI uses `SAMSUNG_I2S_DAI`; the voice-call DAI is provided by this driver; Bluetooth uses `bt-sco-pcm`.

## Risks
Static global card, DAI, jack, and GPIO arrays are mutated at probe time, which is fragile for multiple instances. All DAI links parse the same codec phandle. Headset classification depends on ADC thresholds and temporary regulator state. Error paths do not put every per-link phandle already assigned inside the loop.

## Test/build signals
Build requires `CONFIG_SND_SOC_SAMSUNG_ARIES_WM8994` with WM8994, BT SCO, IIO, EXTCON, and Samsung I2S enabled. Runtime signals include successful card registration, dock jack events through extcon, headset/headphone classification, media button reporting, and working HiFi/baseband/Bluetooth DAI links.
