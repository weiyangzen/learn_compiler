# Research: sources/linux/sound/pci/lola/lola.c

## Purpose

`lola.c` is the core Digigram Lola PCIe ALSA driver file. It handles module parameters, PCI probing, BAR mapping, controller reset, CORB/RIRB command transport, interrupt handling, topology parsing, and handoff to PCM, mixer, clock, and optional proc setup.

## Important APIs and Data Structures

- Module parameters `index`, `id`, `enable`, `granularity`, and `sample_rate_min` configure ALSA card numbering and Lola clock limits.
- `lola_codec_write`, `lola_codec_read`, and `lola_codec_flush` send pseudo-codec verbs via CORB and collect responses from RIRB.
- `lola_interrupt` acknowledges BAR1 stream interrupts and BAR0 controller/RIRB status, then calls `lola_pcm_update`.
- `lola_create`, `lola_parse_tree`, and `lola_probe` build the device instance and ALSA card.
- `struct pci_driver lola_driver` matches Digigram vendor device `0x0001`.

## Control Flow

Probe allocates an ALSA card, enables the PCI device, maps BAR0 and BAR2 as Lola BAR0/BAR1, resets the controller, requests the shared IRQ, reads stream counts from `DEVER`, sets up CORB/RIRB DMA, names the card, and enables interrupts. It then parses the pseudo-codec tree: vendor and function type are validated, capture/playback streams and pins are initialized, optional clock and mixer widgets are parsed, clock events are enabled, PCM devices and mixer controls are created, debug proc entries may be added, and the card is registered.

## Dependencies

This file depends on PCI managed resource helpers, ALSA card/PCM/control APIs, DMA page allocation, interrupt APIs, and the internal functions declared in `lola.h`. Hardware dependencies include BAR0 CORB/RIRB registers, BAR1 interrupt and stream status registers, and the Digigram codec verb protocol.

## Integration Points

`lola.c` is the owner of `struct lola` lifetime and the bridge between PCI and ALSA. It calls `lola_init_pcm`, `lola_init_pins`, `lola_init_clock_widget`, `lola_init_mixer_widget`, `lola_create_pcm`, `lola_create_mixer`, and `lola_proc_debug_new`; other files call its codec command helpers.

## Risks

The CORB/RIRB path has timeout and fallback-to-polling behavior; lost interrupts or stale command counts can block codec reads. Interrupt handling touches stream state under `reg_lock` and notifies ALSA after unlocking, so stream arrays must remain valid. Probe validation of stream and pin counts protects fixed-size arrays; incorrect hardware caps could otherwise overflow cached topology.

## Test and Build Signals

Build signals include a linked `snd-lola` object with no unresolved internal helpers. Runtime signals include successful PCI probe, valid Digigram vendor `0x1369`, nonzero stream counts within limits, card registration, working period interrupts, and absence of `RIRB response error`, `invalid DEVER`, or `Unknown codec vendor` messages.
