# Research: sources/linux/sound/core/jack.c

## Purpose
This file implements the ALSA jack abstraction layer. It creates jack objects, optional ALSA kcontrols, optional input devices, debugfs injection nodes, key mappings, and report propagation for physical or logical jack state.

## Important APIs/Data Structures
`struct snd_jack` is the card-owned jack object. `struct snd_jack_kctl` binds one ALSA kcontrol to a mask of jack status bits. Public APIs include `snd_jack_new()`, `snd_jack_add_new_kctl()`, `snd_jack_set_key()`, and `snd_jack_report()`.

## Control Flow
`snd_jack_new()` optionally creates an initial jack kcontrol, allocates a jack, optionally allocates an input device, configures switch capabilities, and registers the jack as an ALSA device. Device registration names and registers the input device and configures key capabilities. Reports cache hardware status, update each kcontrol unless software injection is active for its mask, and report input keys/switches for unmasked bits. Free removes kcontrols, disconnects input/debugfs state, calls private cleanup, and frees jack memory.

## Dependencies
It depends on ALSA control helpers from `ctljack.c`, ALSA device lifetime, Linux input subsystem, debugfs, and configuration gates for input-device and injection-debug support.

## Integration Points
Codec and machine drivers create jacks through this layer. Kcontrols expose state to ALSA userspace, while input devices expose switch/key events to the Linux input stack.

## Risks
The kcontrol allocation path can leak if `snd_ctl_add()` succeeds but later allocation fails; the code frees the kcontrol in that path but callers must handle early returns. Injection masks intentionally suppress hardware reports for selected kcontrols/input bits. Input device lifetime differs before and after registration.

## Test/Build Signals
Runtime checks include visible jack kcontrols, input switch events, debugfs injection behavior when enabled, hot-unplug cleanup, and no stale debugfs nodes after disconnect.
