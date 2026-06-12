# Research: sources/linux/drivers/input/joystick/iforce/iforce-ff.c

## Purpose
This file implements upload-time translation from Linux force-feedback effects into I-Force device command packets. It handles periodic, constant, spring, and damper effects by allocating on-device modifier memory and sending parameter/core packets.

## Important APIs/data structures
The main exported APIs are `iforce_upload_periodic()`, `iforce_upload_constant()`, and `iforce_upload_condition()`. They operate on `struct iforce`, `struct ff_effect`, and `struct iforce_core_effect` from `iforce.h`. Modifier allocation uses `struct resource` chunks inside `iforce->device_memory` protected by `mem_mutex`.

## Control flow
Each upload function compares the new effect with the old one using `need_*` helpers. Changed or new modifiers are allocated if needed and sent using `make_period_modifier()`, `make_magnitude_modifier()`, `make_envelope_modifier()`, or `make_condition_modifier()`. `make_core()` sends the common effect descriptor and restarts playback if the effect was meant to be playing.

## Dependencies
The file depends on command constants, byte helpers, and transmit functions from `iforce.h`/`iforce-packets.c`, plus the input FF effect model. It uses the kernel resource allocator to represent the device's limited effect memory.

## Integration points
`iforce-main.c` installs these upload functions as callbacks through `input_ff_create()`. The generated packets flow through `iforce_send_packet()` to either USB or serio transport. Effect state flags are shared with packet status processing in `iforce-packets.c`.

## Risks
Condition scaling comments note arithmetic right-shift portability concerns. `iforce_upload_condition()` accepts only `FF_SPRING` and `FF_DAMPER`, while `need_condition_modifier()` warns for non-spring/friction naming mismatch. Modifier reuse on updates assumes old resource chunks remain valid.

## Test/build signals
Build requires the common iforce object. Runtime tests should upload each supported FF effect type, update parameters without reallocating, exhaust device memory to see `-ENOSPC`, verify playback restart after core changes, and confirm ready/status packets clear update flags.
