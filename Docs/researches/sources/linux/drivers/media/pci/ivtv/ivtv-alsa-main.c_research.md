# Research: sources/linux/drivers/media/pci/ivtv/ivtv-alsa-main.c

## Purpose
This file implements module-level ALSA integration for ivtv PCM capture streams. It creates and registers an ALSA card per ivtv device that exposes an enabled ivtv PCM encoder stream.

## Important APIs/Data Structures
Important functions include `snd_ivtv_init()`, `ivtv_alsa_load()`, `ivtv_alsa_init()`, `snd_ivtv_exit()`, and `ivtv_alsa_exit()`. It uses `struct snd_ivtv_card` from `ivtv-alsa.h`, ALSA `struct snd_card`, module parameters `debug` and `index`, and the external ivtv hook `ivtv_ext_init`.

## Control Flow
Module init sets `ivtv_ext_init` to `ivtv_alsa_load()`. When the main ivtv driver invokes that hook for a card, the ALSA layer checks whether the PCM stream is enabled and no ALSA card exists, creates an ALSA card, allocates `snd_ivtv_card`, names the card, creates the PCM device, stores `itv->alsa`, and registers the card. Module exit finds the ivtv PCI driver and walks its devices to free ALSA cards, then clears `ivtv_ext_init`.

## Dependencies
The file depends on ivtv driver state, ivtv version, the ALSA core/init APIs, the PCM creation helper from `ivtv-alsa-pcm.c`, and PCI driver device iteration.

## Integration Points
It is the top-level object for `ivtv-alsa.o`. It attaches `struct snd_ivtv_card` to both the ALSA card private data and `struct ivtv::alsa`, enabling PCM callbacks to reach ivtv stream state.

## Risks
The extension-hook model means load/unload ordering with the main ivtv module matters. Error unwinding must avoid double-freeing `itvsc` because ALSA card private cleanup can also release it. Exit code assumes the ivtv driver can be found on the PCI bus.

## Test/Build Signals
Build signals include ALSA core symbols and `snd_ivtv_pcm_create()` resolution. Runtime signals include module load logs, one ALSA card per eligible ivtv instance, correct `/proc/asound` names, and clean module unload that clears `itv->alsa`.
