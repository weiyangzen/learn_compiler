# Research: sources/linux/sound/ac97/snd_ac97_compat.c

## Purpose
Provides compatibility glue between the newer AC97 bus codec device and legacy `struct snd_ac97` operations used by older ALSA/SoC code.

## Important APIs/Data Structures
Exports `snd_ac97_compat_alloc()`, `snd_ac97_compat_release()`, and compatibility `snd_ac97_reset()`. It defines legacy bus ops that forward reset, warm reset, read, and write to `ac97_controller_ops`.

## Control Flow
Allocation creates a legacy `snd_ac97`, binds it to a static compat bus, copies codec number/id, and stores the new codec device as private data. Reset optionally tries warm reset, reads vendor ID registers through forwarded ops, then falls back to cold plus warm reset.

## Dependencies
Depends on legacy `<sound/ac97_codec.h>`, new AC97 controller/codec headers, ALSA SoC compat expectations, and local ID matching helper.

## Integration Points
Included only for `CONFIG_AC97_BUS_COMPAT`; lets code expecting `snd_ac97` operate on codecs discovered by the new bus.

## Risks
A static compat bus is shared, so the private data on each allocated `snd_ac97` is critical for routing operations. Reset return values must match legacy expectations of warm-success `1`, cold-success `0`, and `-ENODEV` for ID mismatch.

## Test/Build Signals
Build signal is `CONFIG_AC97_BUS_COMPAT`. Runtime tests should allocate/release compat objects and verify read/write/reset forwarding to a controller.
