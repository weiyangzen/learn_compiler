# Research: sources/linux/sound/usb/clock.c

## Purpose
`clock.c` implements USB Audio Class clock topology traversal and sample-rate programming for UAC1, UAC2, and UAC3 streams. It finds usable clock sources behind selectors/multipliers, validates clock validity, and applies endpoint or clock-source sample-rate controls.

## Important APIs/data structures
Public functions are `snd_usb_clock_find_source()`, `snd_usb_init_sample_rate()`, and `snd_usb_set_sample_rate_v2v3()`. Internal descriptor unions abstract UAC2/UAC3 clock source, selector, and multiplier descriptors. Helpers such as `snd_usb_find_clock_source()`, `uac_clock_selector_get_val()`, and `uac_clock_source_is_valid()` implement descriptor lookup and class-specific control requests.

## Control flow
For UAC2/UAC3, `snd_usb_clock_find_source()` calls `__uac_clock_find_source()`, which recursively follows source, selector, and multiplier entities with a 256-bit visited set to reject loops. Selectors read the current pin, optionally auto-select another valid source, and verify writeback. `snd_usb_init_sample_rate()` dispatches to UAC1 endpoint sample-rate control or UAC2/UAC3 clock-source programming. UAC2/UAC3 setup first finds a clock, sets the requested rate if writable, handles selected quirks, then validates the clock again.

## Dependencies
It depends on USB audio descriptors, `helper.c` descriptor/control helpers, `card.h` audioformat fields, ALSA logging, and `quirks.h` flags such as skipped selectors, ignored clock source, and sample-rate read behavior.

## Integration points
`endpoint.c` calls `snd_usb_init_sample_rate()` during endpoint prepare and uses clock refs for shared rate consistency. `format.c` calls `snd_usb_set_sample_rate_v2v3()` while validating rate tables.

## Risks
Clock selectors can be unreadable, unwritable, recursive, or invalid. Some devices report false invalidity or need long delays, so quirk paths affect correctness. Rate verification may disagree with requested runtime rate.

## Test/build signals
Useful runtime logs include "recursive clock topology", "clock source is not valid", "cannot set freq", "freq mismatch", and selector write failures. Build coverage requires UAC1, UAC2, and UAC3 descriptor constants.
