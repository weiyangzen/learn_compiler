# Research: sources/linux/sound/pci/oxygen/xonar_wm87x6.c

## Purpose

This file implements Oxygen/Xonar model support for Asus cards built around Wolfson WM8776 and WM8766 converters, specifically Xonar DS/DSX and Xonar HDAV1.3 Slim variants. It maps board-specific GPIO, SPI/I2C codec programming, ALSA mixer controls, jack reporting, PCM hardware limits, HDMI handoff, power management, and register debug dumping into `struct oxygen_model` callbacks selected by PCI subdevice.

## Important APIs/Data Structures

- `struct xonar_wm87x6` extends the generic Xonar state with cached `wm8776_regs`, cached `wm8766_regs`, pointers to capture mux and level-control ALSA controls, an optional headphone jack, and HDMI state.
- Codec access helpers are split by bus and cache discipline: `wm8776_write_spi()`, `wm8776_write_i2c()`, `wm8776_write()`, `wm8776_write_cached()`, `wm8766_write()`, and `wm8766_write_cached()`.
- Board lifecycle callbacks include `xonar_ds_init()`, `xonar_hdav_slim_init()`, cleanup/suspend/resume variants, hardware filters, DAC/ADC parameter callbacks, volume/mute callbacks, and GPIO change handling.
- ALSA controls are declared in `ds_controls`, `hdav_slim_controls`, and `lc_controls`; helper macros pack register, bit, field, range, inversion, and limiter/ALC mode flags into `private_value`.
- `model_xonar_ds` and `model_xonar_hdav_slim` are the exported behavior tables consumed by the Oxygen PCI layer through `get_xonar_wm87x6_model()`.

## Control Flow

Initialization seeds cached WM8776/WM8766 defaults, writes reset/configuration sequences to the codecs, configures board GPIO direction/data/interrupt masks, enables outputs, registers components, and creates a headphone jack on DS boards. The HDAV Slim path initializes only WM8776 plus HDMI/UART support and uses 2-wire control instead of SPI.

Mixer control callbacks read or update cached codec registers under `chip->mutex`, then emit hardware writes only when values change. Input mux control enforces DS line/mic exclusivity, updates the physical input-route GPIO, and notifies the sibling control when it is implicitly changed. Level-control selection toggles WM8776 limiter/ALC enable bits and marks the mode-specific controls active or inactive.

Playback volume writes use master registers when all relevant channels match and per-channel writes with update bits when they differ. Resume replays cached codec state before enabling outputs and rechecking headphone state. GPIO interrupts call `xonar_ds_handle_hp_jack()`, which gates front speaker output, mutes WM8766 surround-style outputs while headphones are inserted, and reports `SND_JACK_HEADPHONE`.

## Dependencies

The file depends on the Oxygen framework and Xonar helper layer (`xonar.h`) for model registration, GPIO/SPI/I2C access, HDMI helpers, generic output gating, and common GPIO switch controls. WM8776/WM8766 register constants come from `wm8776.h` and `wm8766.h`. ALSA core/control/jack/PCM/info/TLV APIs provide the user-visible mixer, jack, PCM hardware, and debug surfaces.

## Integration Points

`get_xonar_wm87x6_model()` is the externally visible selector called by the broader Xonar/Oxygen PCI device table. `struct oxygen_model` callbacks are invoked by the Oxygen core during probe, suspend/resume, PCM setup, mixer creation, mute/volume changes, GPIO interrupts, and proc/debug register dumps. HDMI-specific callbacks integrate HDAV Slim with the Xonar HDMI helper path.

## Risks

Register cache correctness is critical because cached values drive resume, mixer reads, and write elision. The WM8776 volume update path compares the right DAC value against the left cached register in one branch, which is a maintenance-sensitive area for channel-specific update bugs. ALSA control `private_value` bit packing is dense and easy to break if register indices, masks, or mode flags exceed their assumed widths. GPIO polarity differs between boards, so confusing DS and Slim constants could mute outputs or disable HDMI unexpectedly.

## Test/Build Signals

The file should build with the Oxygen/Xonar driver configuration and requires the WM8776/WM8766 headers plus Xonar HDMI helpers. Useful runtime signals are ALSA mixer enumeration for DS and HDAV Slim controls, headphone jack state changes on DS GPIO interrupts, codec register dumps showing cached values after resume, HDMI playback on HDAV Slim, and successful ADC rates limited to 96 kHz by `wm8776_adc_hardware_filter()`.
