# Research: sources/linux/include/linux/wm97xx.h

## Purpose
This header defines register bits, data structures, callbacks, and helper APIs for Wolfson WM97xx AC97 codec touchscreen, auxiliary ADC, GPIO, battery, and machine-specific accelerated touch support.

## Important APIs/data structures
- Register constants cover WM97xx digitiser registers and WM9705/9712/9713-specific bits, rates, ADC selections, pen detection, pullups, GPIOs, IDs, and AC97 timing.
- Return-code bits `RC_AGAIN`, `RC_VALID`, `RC_PENUP`, and `RC_PENDOWN` describe sample-reader state.
- `struct wm97xx_data` carries sampled X/Y/pressure data.
- GPIO enums describe status, direction, polarity, sticky behavior, and wake behavior.
- `struct wm97xx_codec_drv` abstracts codec-specific polling, touch reads, accelerated mode, PHY initialization, digitiser enable/restore, and aux preparation.
- `struct wm97xx_mach_ops` supplies machine-specific accelerated touch and pre/post-sample hooks.
- `struct wm97xx` is the main device state, including cached registers, codec/input/ac97/devices, mutex, delayed work, workqueue, pen IRQ, rates, state bits, variant, and suspend mode.
- APIs cover GPIO get/set/config, suspend mode, AC97 register read/write, aux ADC read, and machine ops registration.

## Control flow
The codec driver identifies the variant, initializes digitiser/PHY state, and either polls touch data through delayed work or uses accelerated AC97 slot readback with machine ops. GPIO and aux ADC helpers route through codec register access protected by the codec mutex. Battery and touch platform devices hang off the shared codec state.

## Dependencies
The header depends on ALSA sound core/PCM/AC97 headers, input layer, platform device support, list/types, mutex/workqueue types through included headers, and codec-specific implementation files.

## Integration points
ALSA AC97 codec drivers, input touchscreen drivers, platform machine code, battery/power support, and optional accelerated touch hardware use this API. External codec driver instances `wm9705_codec`, `wm9712_codec`, and `wm9713_codec` are declared for variant binding.

## Risks
Register bit definitions vary by codec variant; using the wrong driver callbacks can misprogram hardware. Polling/accelerated paths share pen state and delayed work, so synchronization matters. AC97 register access must be serialized by `codec_mutex`. Suspend mode and pen wake settings affect power behavior.

## Test/build signals
Build with ALSA AC97, input, platform, and WM97xx codec drivers. Runtime signals include valid touch coordinates/pressure, pen-up/down transitions, aux ADC reads, GPIO configuration, suspend/resume digitiser restore, and battery platform data use.
