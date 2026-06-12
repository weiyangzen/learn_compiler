# Research: sources/linux/sound/soc/codecs/88pm860x-codec.c

## Purpose
This file implements the Marvell 88PM860x ASoC codec driver. It defines codec controls, DAPM widgets and routes, PCM and I2S DAIs, stream format/rate setup, mute and bias handling, jack and short-circuit detection IRQ handling, and platform-driver registration against the 88PM860x MFD device.

## Important APIs and Data Structures
`struct pm860x_priv` is the main private state: system/PCM clock fields, clock direction, component pointer, I2C client, regmap, MFD chip pointer, detection state, four IRQ numbers, and IRQ names. `struct pm860x_det` stores registered headphone and microphone jack objects plus report masks.

The component driver `soc_component_dev_pm860x` registers controls, DAPM widgets, DAPM routes, bias-level handling, probe/remove hooks, idle bias behavior, power-down timing, and endianness. Two codec DAIs are defined in `pm860x_dai`: `"88pm860x-pcm"` and `"88pm860x-i2s"`, both stereo playback/capture with S16_LE and S18_3LE formats.

Custom mixer helpers implement sidetone table mapping and inverted output volume writes. Public jack helper APIs exported from this file are `pm860x_hs_jack_detect()` and `pm860x_mic_jack_detect()`.

## Control Flow
Platform probe obtains the parent `pm860x_chip`, selects the primary or companion I2C/regmap based on chip ID, stores driver data, resolves four IRQ resources relative to `chip->irq_base`, copies IRQ names, and registers the component with both DAIs.

Component probe initializes the component regmap and requests four threaded IRQs using `pm860x_component_handler()`. Remove frees those IRQs. The IRQ handler reads status and shorts registers, computes headphone, hook, microphone, headset-short, and lineout-short reports from enabled masks, reports to registered ASoC jacks, and emits debug messages.

Bias transition to standby from off enables the audio PLL and audio section, waits, then releases reset. Bias off clears audio section bits. DAPM events mute DACs during power transitions, enable/disable DAC/modulator bits, and trigger RSYNC changes so RSYNC-domain register writes take effect.

PCM `hw_params` accepts 16 or 18-bit widths and rates 8, 16, 32, or 48 kHz, programming `PM860X_PCM_IFACE_2` and `PM860X_PCM_RATE`. I2S `hw_params` accepts 16 or 18-bit widths and rates from 8 kHz through 48 kHz including 11.025, 22.05, and 44.1 kHz, programming `PM860X_I2S_IFACE_2` and `PM860X_I2S_IFACE_4`. DAI format handlers support I2S mode and master/slave choices constrained by `pm860x->dir`; `set_sysclk` only accepts output clock direction and records codec clock-master mode.

## Dependencies
The driver depends on the 88PM860x MFD core (`linux/mfd/88pm860x.h`), I2C access helpers such as `pm860x_reg_read()`, `pm860x_reg_write()`, and `pm860x_set_bits()`, regmap, platform IRQ resources, ALSA ASoC component/DAI/DAPM/control APIs, jack reporting, and trace hooks for jack IRQs. It includes `88pm860x-codec.h` for register definitions and exported helper declarations.

## Integration Points
The platform driver binds to an MFD-created platform device named `"88pm860x-codec"`. Board or machine drivers bind codec DAIs by name, call DAI sysclk/format/hw_params through ASoC, and can call exported jack-detection helpers to attach `snd_soc_jack` objects. Kconfig symbol `SND_SOC_88PM860X` and the codecs Makefile build this file into `snd-soc-88pm860x.o`.

## Risks
The DAI sysclk implementation rejects input direction, with a comment that slave mode is unsupported, but the I2S/PCM format functions also contain slave-mode branches keyed on `pm860x->dir`; machine-driver expectations around clock direction need careful validation. IRQ probe requests four IRQs unconditionally, so platform resource definitions must be complete. The IRQ handler reports only nonzero events; absence removal paths depend on masks and jack core behavior. RSYNC-domain updates rely on DAPM sequencing, so route changes can affect whether analog writes become effective.

## Test and Build Signals
Build signals include `CONFIG_SND_SOC_88PM860X` with `CONFIG_MFD_88PM860X` resolving MFD APIs and the codec object. Runtime signals include successful platform probe with four IRQ resources, component probe requesting all IRQs, ALSA controls appearing, DAPM routes powering outputs and inputs, PCM/I2S streams accepting only supported widths/rates, mute changes toggling DAC offset bits, and jack reports matching status/short register changes.
