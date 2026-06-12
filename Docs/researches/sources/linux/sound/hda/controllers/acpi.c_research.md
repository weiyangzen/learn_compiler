# Research: sources/linux/sound/hda/controllers/acpi.c

## Purpose
This file implements an ALSA HD-audio controller driver for ACPI-advertised platform devices. It wraps the shared `struct azx` controller core in an ACPI/platform-device shell, maps MMIO/IRQ resources from ACPI `_CRS`, probes codecs asynchronously, and registers an ALSA card.

## Important APIs/Data Structures
- `struct hda_acpi` stores the embedded `struct azx`, ALSA card, platform device, mapped register base, async probe work, and optional match data.
- `struct hda_data` provides optional ACPI match customization for card names and `driver_caps`.
- `hda_acpi_create()` initializes the `azx` object, HDA bus, and low-level ALSA device.
- `hda_acpi_init()` maps resources, requests IRQ, configures stream counts, allocates stream resources, initializes the controller, and fills card identity.
- `hda_acpi_probe_work()` performs controller initialization, codec probing/configuration, and card registration.

## Control Flow
`hda_acpi_probe()` allocates the wrapper and card, resolves match data or default empty data, initializes work, creates the `azx`/bus device, stores the card as driver data, and schedules `probe_work`. The work item calls `hda_acpi_init()`, then `azx_probe_codecs()`, `azx_codec_configure()`, and `snd_card_register()` before marking the chip running. Remove frees the card. Shutdown stops the chip if running. System sleep delegates to runtime PM force helpers and updates ALSA power state.

## Dependencies
The driver depends on platform device and ACPI matching, shared HDA controller helpers from `hda_controller.h`, ALSA card/device lifecycle APIs, and shared `azx_*` functions for stream, codec, interrupt, and chip control.

## Integration Points
The ACPI match table binds `NVDA2014` and `NVDA2015` to NVIDIA-specific `hda_data` using `AZX_DCAPS_CORBRP_SELF_CLEAR`. The platform driver registers under `KBUILD_MODNAME`, and the Kconfig/Makefile pair exposes it as `snd-hda-acpi`. It integrates with the shared HDA bus by calling `azx_bus_init()`, codec probing/configuration helpers, and common IRQ handling.

## Risks
The async probe path returns from `probe()` before hardware initialization finishes, so cleanup must cancel `probe_work` before freeing resources; `hda_acpi_dev_free()` does this. If initialization fails inside the work item, errors are not returned to driver core after probe has succeeded. The code assumes ACPI resources provide one memory resource and one IRQ. Runtime PM hooks are minimal and rely on shared chip state.

## Test/Build Signals
Build requires `CONFIG_SND_HDA_ACPI` and `CONFIG_ACPI`. Runtime signals include successful ACPI match, mapped HDA register resource, IRQ request, nonzero codec mask, card longname containing MMIO address/IRQ, and a registered ALSA card. Failure logs include IRQ request errors, missing codecs, and stream allocation failures.
