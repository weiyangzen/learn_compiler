# Research: sources/linux/sound/pcmcia/pdaudiocf/pdaudiocf.c

## Purpose

`pdaudiocf.c` is the PCMCIA bus-facing ALSA driver for the Core Sound PDAudio-CF card. It manages card-slot selection, ALSA card allocation, PCMCIA I/O/IRQ configuration, resource assignment, card registration, detach cleanup, and optional PCMCIA suspend/resume callbacks.

## Important APIs and Data Structures

- Module parameters include per-card `index`, `id`, and `enable`.
- `card_list[SNDRV_CARDS]` tracks allocated ALSA cards by parameter slot.
- `snd_pdacf_probe()` handles PCMCIA card insertion/probe.
- `pdacf_config()` requests PCMCIA I/O, installs a threaded IRQ using `pdacf_interrupt` and `pdacf_threaded_irq`, enables the PCMCIA device, and assigns ALSA resources.
- `snd_pdacf_assign_resources()` fills port/IRQ state, creates the AK4117 receiver, names the card, creates PCM, and registers the card.
- `snd_pdacf_detach()` disconnects and frees the card on removal.
- `pdacf_cs_driver` registers the PCMCIA driver and device ID table.

## Control Flow

Probe finds a free ALSA card slot, honors the corresponding `enable[]` flag, allocates an ALSA card, creates a `struct snd_pdacf` with `snd_pdacf_create()`, registers a low-level ALSA device free callback, links the PCMCIA device through `link->priv`, configures I/O resource width/length and config flags, then calls `pdacf_config()`.

Configuration sets the PCMCIA config index and IRQ flags, requests I/O space, requests a shared threaded IRQ, enables the PCMCIA function, and calls `snd_pdacf_assign_resources()`. Resource assignment records the I/O base and IRQ, marks the chip configured, creates the AK4117 interface, formats card names, creates PCM support, and registers the ALSA card. The IRQ is then stored in `card->sync_irq`.

Removal powers down configured hardware, marks the chip stale, disconnects the ALSA card from userspace, and defers final free until open users close it. The free path releases IRQ and disables the PCMCIA device, clears `card_list`, drops the card pointer, and frees the chip allocation. Suspend/resume delegate to the core PDAudioCF helpers when PM is enabled and the PCMCIA device is present.

## Dependencies

The file depends on ALSA core/initval, Linux module/slab/init support, PCMCIA CIS/config APIs, and the declarations in `pdaudiocf.h`. It calls implementation functions supplied by companion files: card creation, AK4117 setup, PCM creation, powerdown, suspend/resume, and IRQ handlers.

## Integration Points

The driver integrates with PCMCIA through `module_pcmcia_driver()`, `pcmcia_request_io()`, `pcmcia_enable_device()`, and PCMCIA device IDs. It integrates with ALSA through `snd_card_new()`, `snd_device_new()`, `snd_card_register()`, `snd_card_disconnect()`, and `snd_card_free_when_closed()`. IRQ processing is split between a hard IRQ and threaded handler supplied by the lower-level PDAudioCF implementation.

## Risks

Probe and detach span PCMCIA and ALSA lifetimes; cleanup must avoid freeing the chip while users still hold ALSA devices. `pdacf_config()` has multiple failure exits and must release IRQ/I/O state consistently. The global `card_list` slot management must be kept in sync with low-level free. IRQ is requested before `pcmcia_enable_device()`, so failure ordering is important. Removal marks stale state to prevent later hardware access against a removed card.

## Test and Build Signals

Build signals include successful linkage with `pdaudiocf_core.o`, `pdaudiocf_irq.o`, and `pdaudiocf_pcm.o`. Runtime signals include PCMCIA ID match for `Core Sound`/`PDAudio-CF`, I/O window length 16 assignment, shared threaded IRQ registration, AK4117 and PCM creation, ALSA card registration, clean card removal while streams are open, and suspend/resume delegating without accessing absent devices.
