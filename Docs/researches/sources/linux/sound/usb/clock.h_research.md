# Research: sources/linux/sound/usb/clock.h

## Purpose
`clock.h` exposes the USB-audio clock and sample-rate management entry points used by endpoint and format setup code.

## Important APIs/data structures
The header declares `snd_usb_init_sample_rate()`, `snd_usb_clock_find_source()`, and `snd_usb_set_sample_rate_v2v3()`. The API operates on `struct snd_usb_audio`, `struct audioformat`, clock IDs, validation flags, and integer sample rates.

## Control flow
There is no executable control flow. Callers use `snd_usb_clock_find_source()` to resolve a terminal clock reference into a leaf clock source, `snd_usb_set_sample_rate_v2v3()` to probe or set UAC2/UAC3 clock frequency, and `snd_usb_init_sample_rate()` to perform protocol-specific setup.

## Dependencies
The header depends on prior declarations of `struct snd_usb_audio` and `struct audioformat`, typically supplied through `usbaudio.h` and `card.h` by users.

## Integration points
`endpoint.c` includes this header for prepare-time sample-rate initialization. `format.c` includes it to validate UAC2/UAC3 advertised rates. Other USB-audio code can share the current clock-source resolution behavior without duplicating descriptor traversal.

## Risks
The API returns mixed semantics: `snd_usb_set_sample_rate_v2v3()` may return zero for read-only/nonexistent clock controls, a positive actual rate, or a negative errno. Callers must preserve those distinctions.

## Test/build signals
Compilation catches missing forward declarations or signature drift. Runtime validation is indirect through rate parsing, endpoint prepare, and clock-selection logs emitted by `clock.c`.
