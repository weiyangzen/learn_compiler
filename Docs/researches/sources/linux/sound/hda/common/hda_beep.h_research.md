# Research: sources/linux/sound/hda/common/hda_beep.h

## Purpose
`hda_beep.h` declares the optional digital beep input interface for HD-audio codecs. It lets codec drivers attach a beep generator NID to a Linux input device when `CONFIG_SND_HDA_INPUT_BEEP` is enabled.

## Important APIs/data structures
- `HDA_BEEP_MODE_OFF` and `HDA_BEEP_MODE_ON` define beep enable modes.
- `struct hda_beep` stores the input device, codec pointer, physical path string, current tone, beep NID, registration/enabled/playing flags, codec-specific linear tone flag, power-retention flag, work item, and optional power hook.
- Enabled builds declare `snd_hda_enable_beep_device()`, `snd_hda_attach_beep_device()`, and `snd_hda_detach_beep_device()`.
- Disabled builds provide no-op attach/detach inline stubs.

## Control flow
This header only declares the interface. Codec drivers attach a beep device during codec setup, use enable/disable helpers according to module or codec policy, and detach during codec cleanup. Workqueue-backed beep handling is implied by `beep_work`.

## Dependencies
It includes `<sound/hda_codec.h>` and references `struct input_dev`, `struct work_struct`, and `struct hda_codec` through kernel headers reachable in normal builds.

## Integration points
`codec.c` calls `snd_hda_detach_beep_device()` during unbind cleanup and stores `codec->beep_mode` from controller probe options. Codec-specific drivers can allocate and configure `struct hda_beep`.

## Risks
- Behavior is compile-time dependent; callers must tolerate no-op stubs when input beep support is disabled.
- Power handling is delegated through `power_hook` and `keep_power_at_enable`; incorrect use can leave codecs powered unnecessarily or fail to sound the beep.
- `linear_tone` is codec-specific, so generic code must not assume one tone scale across vendors.

## Test/build signals
- Build variants should include enabled and disabled `CONFIG_SND_HDA_INPUT_BEEP`.
- Runtime signals include presence of an input beep device, successful enable/disable, tone generation, and clean detachment during codec unbind.
