# Research: sources/linux/sound/hda/controllers/cix-ipbloq.c

## Purpose
This file implements the CIX Sky1 IPBLOQ HD-audio platform controller driver. It adapts the shared `azx` HDA controller to CIX-specific reset, clock, reserved-memory, polling, aligned-MMIO, and DMA address-offset requirements.

## Important APIs/Data Structures
- `struct cix_ipbloq_hda` embeds `struct azx` and stores device, MMIO base, reset control, and two clocks.
- `cix_ipbloq_hda_create()` initializes controller state, HDA bus, polling/aligned-MMIO flags, address offset, jack polling, and low-level ALSA device registration.
- `cix_ipbloq_hda_init()` maps MMIO, requests IRQ, reads GCAP stream counts, allocates streams/pages, initializes the chip, detects codecs, and names the ALSA card.
- `cix_ipbloq_hda_probe_codec()` probes codecs, configures them, registers the card, marks the controller running, and sets power-save timeout.
- Runtime PM callbacks enable/disable clocks, toggle reset, and reinitialize the chip after resume.

## Control Flow
Probe allocates the wrapper, acquires reset and `ipg`/`per` clocks, sets a 32-bit coherent DMA mask, initializes reserved memory if available, creates the ALSA card and HDA controller, enables runtime PM, resumes the device, initializes hardware, probes/configures codecs, then drops the runtime PM reference. Remove frees the ALSA low-level device/card and disables runtime PM. Runtime suspend stops the running chip, enters link reset, and disables clocks. Runtime resume enables clocks, asserts/deasserts reset, and reinitializes the controller if it was running.

## Dependencies
The file depends on platform device, device tree matching, clock and reset frameworks, reserved memory, runtime PM, DMA mask setup, and shared HDA controller helpers. It uses aligned MMIO and polling mode because the hardware cannot clear `RIRBSTS.RINTFL` reliably.

## Integration Points
Device-tree binding is via compatible string `cix,sky1-ipbloq-hda`. Kconfig selects `SND_HDA_ALIGNED_MMIO`, matching the driver's `chip->bus.core.aligned_mmio = 1`. The driver feeds the shared core through `azx_bus_init()`, `azx_init_streams()`, `azx_init_chip()`, `azx_probe_codecs()`, and `azx_codec_configure()`. It sets `addr_offset` to translate host-to-HDAC DMA addresses.

## Risks
Polling mode and `not_use_interrupts` are required to avoid interrupt storms; changing them risks unusable hardware. Runtime resume has multiple failure points after clocks are enabled, so error unwinding must preserve a recoverable power state. The fixed 32-bit DMA mask and large negative address offset are platform assumptions. `bus_probing` is cleared only on the success path in `cix_ipbloq_hda_probe_codec()`, so early errors can leave that flag set.

## Test/Build Signals
Build requires `CONFIG_SND_HDA_CIX_IPBLOQ` with `ARCH_CIX` or `COMPILE_TEST` and aligned MMIO support. Runtime signals include successful reset/clock acquisition, reserved memory initialization or benign `-ENODEV`, nonzero codec mask, registered ALSA card, and stable polling behavior without RIRB interrupt storms.
