# Research: sources/linux/sound/pci/cs5535audio/cs5535audio_olpc.c

## Purpose

`cs5535audio_olpc.c` adds OLPC XO-1-specific audio behavior on top of the CS5535audio AC97 driver. It controls analog-input routing, microphone bias, AC97 capability quirks, and replacement mixer controls for the AD1888 codec on OLPC hardware.

## Important APIs and Data Structures

- `olpc_analog_input()` toggles the AD1888 high-pass-filter disable bit and the `OLPC_GPIO_MIC_AC` GPIO.
- `olpc_mic_bias()` controls AD1888 V_REFOUT as the XO-1 microphone bias enable, with inverted register semantics.
- `olpc_cs5535audio_ctls[]` defines ALSA mixer controls `"DC Mode Enable"` and `"MIC Bias Enable"`.
- `olpc_prequirks()` adds `AC97_SCAP_INV_EAPD` for OLPC B3 and later.
- `olpc_quirks()` requests/configures the MIC GPIO, removes generic AD1888 controls, adds OLPC-specific controls, and defaults mic bias off.
- `olpc_quirks_cleanup()` frees the MIC GPIO on OLPC systems.

## Control Flow

All public helpers first check `machine_is_olpc()` where appropriate. During AC97 template setup, `olpc_prequirks()` adjusts AC97 capabilities before mixer creation. After mixer creation, `olpc_quirks()` owns the MIC GPIO, removes generic controls by ID, registers the OLPC controls, and disables mic bias. During capture open/close, inline helpers from the header call `olpc_analog_input()` and `olpc_mic_bias()` to set recording-safe defaults and clear them on close.

## Dependencies

The file depends on ALSA control and AC97 APIs, Linux GPIO APIs, OLPC platform helpers from `<asm/olpc.h>`, and CS5535audio device state from `cs5535audio.h`.

## Integration Points

The core mixer path calls `olpc_prequirks()` and `olpc_quirks()`. PCM capture open/close calls the header wrappers that resolve to these functions in OLPC builds. Card private cleanup calls `olpc_quirks_cleanup()` from the core driver.

## Risks

GPIO ownership and cleanup must stay balanced; failures after `gpio_request()` but before full card registration rely on card cleanup. Control `put` callbacks always return changed, even if the requested state matches current hardware state. Register bit semantics are codec-specific, so applying these paths outside OLPC/AD1888 hardware would be wrong; the `machine_is_olpc()` guard is therefore critical.

## Test and Build Signals

Build signals require `CONFIG_OLPC` with GPIO and AC97 symbols available. Runtime signals are successful MIC GPIO request, absence of the generic `"High Pass Filter Enable"` and `"V_REFOUT Enable"` controls, presence of the two OLPC controls, correct recording LED/mic-bias behavior on capture open/close, and no GPIO leak on driver removal.
