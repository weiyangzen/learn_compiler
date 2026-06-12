# Research: sources/linux/include/sound/soc-jack.h

## Purpose
This header defines ASoC jack reporting objects and helpers for mapping codec/GPIO/ADC jack detection into ALSA jack status, DAPM pin changes, and notifier callbacks.

## Important APIs and Data Structures
`struct snd_soc_jack_pin` maps reported jack status bits to DAPM pin names with optional inversion. `struct snd_soc_jack_zone` maps voltage ranges to jack types and debounce times. `struct snd_soc_jack_gpio` describes GPIO-backed detection, including consumer device, GPIO name/index, report mask, inversion, debounce, wake, private work/notifier/descriptor fields, and an optional status-check callback. `struct snd_soc_jack` stores mutex, ALSA jack pointer, card, pins, status, notifier chain, and voltage zones. APIs report status, add pins/zones/GPIOs, register notifiers, and resolve jack type from mic-bias voltage.

## Control Flow
Card or codec setup creates a jack, adds pins and optional GPIO or voltage zones, and registers notifiers as needed. Detection code calls `snd_soc_jack_report()` with a status and mask. The core updates jack status, notifies listeners, and adjusts associated DAPM pins according to pin masks and inversion.

## Dependencies
The header depends on ALSA jack objects, ASoC cards, DAPM pins, Linux mutexes, notifier chains, delayed work, GPIO descriptors, PM notifiers, and optional `CONFIG_GPIOLIB`.

## Integration Points
It is used by machine drivers, codec drivers, SDCA jack helpers, and simple-card utilities to expose headphone, microphone, headset, button, and accessory detection through the ASoC/ALSA jack framework.

## Risks
GPIO helpers are stubs returning success when GPIOLIB is disabled, so callers must account for unavailable physical GPIO detection. Pin names must match DAPM widget/pin names exactly. Debounce and voltage-zone configuration affects user-visible jack type accuracy, especially for headset microphone detection.

## Test and Build Signals
Build signals include jack users compiling with and without GPIOLIB. Runtime signals include correct ALSA jack status updates, DAPM pin transitions on report masks, notifier delivery, GPIO wake/debounce behavior, voltage-zone jack type selection, and clean GPIO cleanup on removal.
