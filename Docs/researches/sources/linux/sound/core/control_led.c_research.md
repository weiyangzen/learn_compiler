# Research: sources/linux/sound/core/control_led.c

## Purpose
This module bridges ALSA control element LED access flags to the kernel LED trigger subsystem. It tracks controls tagged as speaker or microphone LED controls, computes mute/route state, exposes sysfs controls, and drives `audio-mute` and `audio-micmute` LED triggers.

## Important APIs/Data Structures
`snd_ctl_led` represents one LED group, with mode, trigger type, per-card sysfs children, and a list of tracked controls. `snd_ctl_led_card` represents `/sys/class/sound/ctl-led/<group>/cardN` nodes. `snd_ctl_led_ctl` binds a card, kcontrol, index offset, and LED access bit. Important callbacks are `snd_ctl_led_register()`, `snd_ctl_led_disconnect()`, and `snd_ctl_led_notify()` in `snd_ctl_layer_ops`.

## Control Flow
Module init registers LED triggers, creates the top-level `ctl-led` device and per-group devices, then registers as a control layer. When a card registers, existing controls are scanned and sysfs card nodes are added. Control add/value/info/remove notifications call `snd_ctl_led_notify()`, which adds, moves, removes, or refreshes tracked controls. `snd_ctl_led_set_state()` reads all tracked controls in a group and maps their values through the current mode: follow mute, follow route, forced off, or forced on. Sysfs `attach`, `detach`, and `reset` mutate access bits on chosen controls.

## Dependencies
It depends on ALSA control locking and lookup, card references, Linux device/sysfs APIs, and `led_trigger_register_simple()`/`led_trigger_event()`.

## Integration Points
The integration point is the ALSA control layer registration. It also creates symlinks from the card control device to each LED-card device, so userspace can attach controls by numid or by mixer element identity.

## Risks
The parser in `set_led_id()` accepts several text forms and can silently coerce malformed numeric fields to zero. LED state is aggregated from static `info` and `value` buffers protected by `snd_ctl_led_mutex`, so all callers must preserve that locking. Lifetime depends on card-valid flags matching sysfs removal and control cleanup.

## Test/Build Signals
Build requires LED trigger support and ALSA control-layer symbols. Runtime checks include sysfs mode changes, attach/detach/reset operations, hotplug removal without stale links, and LED trigger brightness changes after muting or routing controls.
