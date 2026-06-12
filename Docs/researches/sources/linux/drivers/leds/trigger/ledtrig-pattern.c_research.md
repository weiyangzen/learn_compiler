# Research: sources/linux/drivers/leds/trigger/ledtrig-pattern.c

## Purpose
This trigger plays user-provided LED brightness patterns in software, high-resolution software, or hardware offload mode.

## Important APIs/Data Structures
`enum pattern_type` distinguishes normal software pattern, high-resolution pattern, and hardware pattern. `struct pattern_trig_data` stores the LED, pattern arrays, pattern length, current tuple index, repeat count, timers, and active type. Sysfs attributes are `pattern`, `hr_pattern`, `hw_pattern`, and `repeat`, with visibility depending on LED class capabilities.

## Control Flow
Activation allocates per-LED state and exposes attributes. Pattern store handlers parse brightness/duration tuples, replace current pattern data, and start playback. Normal software mode uses a `timer_list`; high-resolution mode uses an `hrtimer`; hardware mode calls LED class `pattern_set`. Timer callbacks compute the current brightness and next delay, advance indexes, apply repeat limits, and restart or stop as needed. Deactivation cancels timers, clears hardware patterns, and frees state.

## Dependencies
It depends on LED trigger APIs, LED class pattern callbacks, timer and hrtimer APIs, sysfs parsing, dynamic allocation, and LED brightness setters.

## Integration Points
It provides the generic `pattern` LED trigger used by hardware-independent LED patterns and by hardware LED drivers that implement `pattern_set`/`pattern_clear`. It is also a consumer of LED class pattern capability flags.

## Risks
Pattern parsing and replacement must avoid races with active timers. Hardware and software pattern semantics can differ; hardware drivers may reject patterns accepted by the generic trigger. Repeat handling and zero-duration entries can create busy or surprising behavior if not validated carefully.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_PATTERN`. Runtime signals include visible pattern attributes, correct playback of `brightness duration` tuples, repeat limit behavior, and hardware pattern offload when the LED driver supports it.
