# Research: sources/linux/sound/usb/power.h

## Purpose
This header defines the USB audio UAC3 power-domain model and declares helpers for power-domain state changes plus runtime autosuspend/autoresume wrappers.

## Important APIs/Data Structures
`struct snd_usb_power_domain` stores the UAC3 power-domain ID, D1-to-D0 recovery time, D2-to-D0 recovery time, and the control interface containing the descriptor. The enum values `UAC3_PD_STATE_D0`, `UAC3_PD_STATE_D1`, and `UAC3_PD_STATE_D2` are the states passed to `snd_usb_power_domain_set()`.

Declared APIs are `snd_usb_power_domain_set()`, `snd_usb_find_power_domain()`, `snd_usb_autoresume()`, and `snd_usb_autosuspend()`.

## Control Flow
The header has no executable logic. It defines the state values and function contracts used by PCM runtime paths and descriptor parsing. Callers discover a domain with `snd_usb_find_power_domain()` and later request state transitions with `snd_usb_power_domain_set()`.

## Dependencies
The declarations refer to `struct snd_usb_audio` and `struct usb_host_interface`, so callers must include or forward-declare USB audio and USB core types. The autosuspend/autoresume functions are declared here but implemented elsewhere in the USB audio core, outside this listed file set.

## Integration Points
`pcm.c` consumes `UAC3_PD_STATE_*` and `snd_usb_power_domain_set()` during stream lifecycle changes. Other USB audio parser code can use the discovery helper to associate entities or streams with power domains.

## Risks
The enum is local rather than the raw descriptor value space, so callers must only pass these values or validated equivalents. Since autosuspend/autoresume declarations sit beside UAC3 power-domain APIs, call sites need to distinguish USB runtime PM from UAC3 logical power state.

## Test/Build Signals
Build validation is signature agreement between this header, `power.c`, and other USB audio objects. Runtime validation is indirect through PCM suspend/resume and hw_params paths on devices that expose UAC3 power-domain descriptors.
