# Research: sources/linux/sound/pci/ctxfi/xfi.c

## Purpose
This file is the PCI module entry point for Creative X-Fi ctxfi devices. It binds PCI IDs, creates ALSA cards, constructs the ATC object, registers ALSA devices, and handles remove plus optional suspend/resume.

## Important APIs and Data Structures
Module parameters include `reference_rate`, `multiple`, `index`, `id`, `enable`, and `subsystem`. `ct_pci_dev_ids` matches Creative 20k1 and 20k2 devices and stores ATC type in `driver_data`. The main driver callbacks are `ct_card_probe()`, `ct_card_remove()`, `ct_card_suspend()`, and `ct_card_resume()`.

## Control Flow
Probe checks card slot availability and enable state, creates an ALSA card, validates module parameters, calls `ct_atc_create()`, stores ATC as private data, creates ALSA devices through `ct_atc_create_alsa_devs()`, sets card names, registers the card, and stores driver data. Remove frees the ALSA card. PM callbacks delegate to `atc->suspend()` and `atc->resume()`.

## Dependencies
The file depends on Linux PCI/module APIs, ALSA core/initval APIs, `ctatc.h`, and `cthardware.h`.

## Integration Points
This is the top-level integration point for ctxfi. ATC creation selects 20k1 or 20k2 hardware backends, and ALSA device creation pulls in mixer, PCM, timer, and resource managers.

## Risks
The static `dev` counter advances across probes and disabled slots; hotplug behavior depends on this simple indexing. Invalid module parameter values are corrected in place. Error handling relies on `snd_card_free()` to unwind ATC and device setup.

## Test and Build Signals
Build signals include successful module compilation and PCI device table registration. Runtime signals include successful probe, correct card longname, ALSA device visibility, and working suspend/resume callbacks.
