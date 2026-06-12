# Research: sources/linux/sound/hda/core/component.c

## Purpose
This file implements HD-audio integration with DRM/display audio components. It manages display power references, codec wake overrides, audio-rate/ELD callbacks, component master binding, notifier registration, and component cleanup.

## Important APIs/Data Structures
- `snd_hdac_set_codec_wakeup()` toggles display-side codec wake override when the DRM component supports it.
- `snd_hdac_display_power()` maintains an HDA-side power bitmask and calls display `get_power()`/`put_power()` operations.
- `snd_hdac_sync_audio_rate()` asks the display driver to program N/CTS-like state for a pin/device.
- `snd_hdac_acomp_get_eld()` fetches display audio enabled state and ELD data.
- `snd_hdac_acomp_register_notifier()`, `snd_hdac_acomp_init()`, and `snd_hdac_acomp_exit()` manage the audio component object and component framework registration.

## Control Flow
Display power changes are serialized by `bus->lock`: enabling sets a bit and, on the first active bit, obtains display power and toggles codec wake; disabling clears a bit and, when no bits remain, drops display power. Component initialization allocates a `drm_audio_component` as devres, stores audio ops, initializes completion, adds a typed component match, and registers this device as component master. Master bind calls `component_bind_all()`, validates display ops, pins the display module, optionally calls audio `master_bind`, and completes waiters. Exit drops active power, deletes the component master, clears bus state, and destroys devres.

## Dependencies
The file depends on Linux component framework, DRM audio component interfaces, module refcounting, PCI/device infrastructure, and HDA core types. Display audio helpers require `CONFIG_SND_HDA_COMPONENT` and are used by `CONFIG_SND_HDA_I915` flows.

## Integration Points
The Intel HDA PCI driver and HDMI/DP codec paths use these helpers to coordinate with graphics drivers. Codec-specific audio ops can translate HDA pin NIDs to display ports using `pin2port`. ELD and audio-rate calls bridge HDA codec state with DRM connector/pipe state.

## Risks
Power reference state is shared across controller and codec users through a bitmask; incorrect index use can leak or prematurely drop display power. Component bind failure must unbind and complete waiters, which this file handles, but callers must still account for asynchronous binding. `snd_hdac_acomp_exit()` warns if display power is still active and attempts cleanup, indicating caller lifecycle imbalance.

## Test/Build Signals
Build signals include successful compilation with component/i915 options. Runtime signals include successful component master bind, valid display ops, stable HDMI/DP ELD retrieval, correct get/put power balance, and no warnings about active display power on exit.
