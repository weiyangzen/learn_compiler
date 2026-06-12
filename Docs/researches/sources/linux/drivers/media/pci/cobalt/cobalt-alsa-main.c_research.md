# Research: sources/linux/drivers/media/pci/cobalt/cobalt-alsa-main.c

## Purpose
Creates and destroys ALSA card instances for Cobalt audio streams. It wraps a `struct cobalt_stream` in `struct snd_cobalt_card`, names the ALSA card, creates the PCM device, and registers it with ALSA.

## Important APIs/Data Structures
Main exported functions are `cobalt_alsa_init` and `cobalt_alsa_exit`. Internal helpers are `snd_cobalt_card_create`, `snd_cobalt_card_set_names`, and private free callbacks. `struct snd_cobalt_card` is defined in `cobalt-alsa.h` and stores the stream, `snd_card`, capture/playback substreams, and PCM position counters.

## Control Flow
`cobalt_alsa_init` allocates a `snd_card`, allocates Cobalt ALSA private state, sets ALSA name fields, calls `snd_cobalt_pcm_create`, assigns `s->alsa` before registration to avoid races, and calls `snd_card_register`. Error paths free the ALSA card and private state. `cobalt_alsa_exit` frees the ALSA card and clears `s->alsa`.

## Dependencies
Depends on ALSA core/init APIs, V4L2 device logging through `cobalt-driver.h`, and PCM creation from `cobalt-alsa-pcm.c`. It assumes the stream is already initialized and backed by a valid `struct cobalt` and PCI device.

## Integration Points
Called by `cobalt_node_register` for non-dummy audio streams. It links the media stream lifecycle to ALSA device creation and stores the back pointer at `struct cobalt_stream::alsa`.

## Risks
There is a double-free risk pattern in the error path: `snd_card_free(sc)` can invoke the private free callback, and the code also calls `kfree(cobsc)` after that. Any change here should verify ownership after `sc->private_free` is set. Registration ordering is intentionally race-sensitive.

## Test/Build Signals
Build requires ALSA symbols selected by Kconfig. Runtime signals are `/proc/asound/cards` entries named `cobalt-<instance>-<channel>`, successful PCM device creation, and clean removal without stale `s->alsa` pointers.
