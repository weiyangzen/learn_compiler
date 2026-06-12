# Research: sources/linux/drivers/media/pci/cx18/cx18-alsa-main.c

## Purpose
Implements the separate cx18 ALSA module that creates ALSA cards for CX23418 PCM capture streams and registers a load hook with the main cx18 driver.

## Important APIs/Data Structures
Key functions are `cx18_alsa_init`, `cx18_alsa_exit`, `cx18_alsa_load`, `snd_cx18_init`, `snd_cx18_exit`, and card-private allocation/free helpers. It uses `struct snd_cx18_card` from `cx18-alsa.h` and `snd_cx18_pcm_create` from `cx18-alsa-pcm.c`. Module parameter `debug` controls ALSA logging.

## Control Flow
Module init assigns `cx18_ext_init = &cx18_alsa_load`. When the main cx18 driver invokes that hook for a card, the ALSA loader verifies the PCM stream is enabled and no ALSA card exists, creates a `snd_card`, creates private state, names the card, creates the PCM device, assigns `cx->alsa`, and registers the ALSA card. Module exit finds the `cx18` PCI driver and iterates devices, freeing any attached ALSA cards, then clears `cx18_ext_init`.

## Dependencies
Depends on the main cx18 driver structures and extension hook, ALSA core APIs, V4L2 device association, and `CX18_VERSION`.

## Integration Points
Integrates with cx18 through `cx18_ext_init`, `struct cx18::alsa`, and the PCM stream `CX18_ENC_STREAM_TYPE_PCM`. ALSA userspace sees the card after `snd_card_register`.

## Risks
Exit uses `driver_find("cx18", &pci_bus_type)` and iterates devices; missing driver references or unexpected device data could affect unload. Error paths call `snd_card_free` and also `kfree(cxsc)` after private_free is configured, so ownership should be checked before modifying.

## Test/Build Signals
Build requires `CONFIG_VIDEO_CX18_ALSA`. Runtime signals include module load/unload logs, ALSA card names `CX18-<instance>`, skipped load when the PCM stream is disabled, and clean unload while cx18 devices are present.
