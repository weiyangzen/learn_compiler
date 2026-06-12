# Research: sources/linux/sound/pci/lola/lola_clock.c

## Purpose

`lola_clock.c` implements Lola clock widget discovery and clock selection. It converts encoded sample-rate values, enforces granularity/rate compatibility, programs hardware granularity, reads clock-list entries, enables unsolicited clock events, and switches internal or valid external clocks.

## Important APIs and Data Structures

- `lola_sample_rate_convert` maps the hardware's coded base, multiplier/divider, and NTSC/PAL adjustment fields to Hz.
- `lola_set_granularity` sends `LOLA_VERB_SET_GRANULARITY_STEPS` and waits for the slow hardware update.
- `lola_init_clock_widget` fills `chip->clock.sample_clock[]`, `idx_lookup[]`, `cur_index`, and `cur_freq`.
- `lola_enable_clock_events`, `lola_set_clock_index`, `lola_set_clock`, and `lola_set_sample_rate` are the runtime clock-control entry points.
- `lola_update_ext_clock_freq` handles unsolicited responses routed from the interrupt path.

## Control Flow

During topology parsing, `lola_init_clock_widget` validates the widget capability type, reads the clock list four entries at a time, filters internal/video rates below `sample_rate_min`, and records board indices separately from filtered ALSA-visible indices. Later, PCM preparation calls `lola_set_sample_rate`, which finds a matching internal clock and delegates to `lola_set_clock`; external clock updates arrive through RIRB unsolicited events and refresh `cur_freq` and `cur_valid`.

## Dependencies

The code depends on `lola_codec_read`, `lola_codec_write`, and `lola_codec_flush` from `lola.c`; clock constants and structures from `lola.h`; and kernel delay helpers. It relies on the clock widget being present and parsed before PCM setup.

## Integration Points

The core parser calls `lola_init_clock_widget` and `lola_enable_clock_events`. The reset path reprograms granularity and clock selection. The PCM path calls `lola_set_sample_rate` before stream format setup, while interrupt processing calls `lola_update_ext_clock_freq` for unsolicited clock notifications.

## Risks

Clock index filtering means user-visible indices must always be translated through `idx_lookup`; bypassing it would select the wrong board entry. Granularity constraints reject high sample rates for small granularities, so module parameter validation and runtime sample-rate constraints must stay aligned. External clocks are accepted only when current and valid, which can produce `-EINVAL` if the board reports no usable frequency.

## Test and Build Signals

Useful signals are successful probe logs for the clock widget, available internal clocks within `sample_rate_min` and `sample_rate_max`, PCM prepare success at 44.1/48/96/192 kHz as allowed by granularity, and clock-event updates without `error in set_clock` or `CLOCK_LIST too big` messages.
