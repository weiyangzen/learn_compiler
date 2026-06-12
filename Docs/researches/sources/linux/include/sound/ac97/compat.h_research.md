# Research: sources/linux/include/sound/ac97/compat.h

## Purpose

This header provides a compatibility bridge from the new AC97 codec-device model to the older `struct snd_ac97` representation used by legacy ALSA AC97 code.

## Important APIs/data structures

- `snd_ac97_compat_alloc(struct ac97_codec_device *adev)`: allocates or builds a legacy `struct snd_ac97` view for a new AC97 codec device.
- `snd_ac97_compat_release(struct snd_ac97 *ac97)`: releases the compatibility object.

## Control flow

A new-style AC97 codec driver or controller that must call legacy ALSA AC97 helpers includes this header, allocates a compatibility `snd_ac97` object for its `struct ac97_codec_device`, uses the old interfaces that require `struct snd_ac97`, and releases the object during remove or error unwind.

## Dependencies

The header includes `<sound/ac97_codec.h>`, which provides the legacy `struct snd_ac97` declaration and related ALSA AC97 definitions. It also depends on `struct ac97_codec_device` from `sound/ac97/codec.h` being available to callers.

## Integration points

This is the explicit handoff point between `include/sound/ac97/codec.h` new-bus devices and older ALSA AC97 bus/build operations. It allows incremental migration without forcing every codec path to be rewritten at once.

## Risks

The compatibility allocation creates lifetime coupling between the new codec device and the old `snd_ac97` object. Drivers must release it exactly once and avoid using it after the underlying codec device is removed. Because it exists for backward compatibility, new code should avoid expanding its use unless it really needs legacy ALSA AC97 helpers.

## Test/build signals

Build signals include configurations where both new AC97 bus headers and legacy `<sound/ac97_codec.h>` users are enabled. Runtime signals include successful allocation during probe, legacy helper calls operating on the compatibility object, and clean release with no leaks or use-after-free reports during driver removal.
