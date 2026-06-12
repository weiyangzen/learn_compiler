# Research: sources/linux/sound/hda/controllers/tegra.c

## Purpose
This file implements the NVIDIA Tegra HD-audio platform controller driver. It adapts the shared `azx` controller core to Tegra's IPFS/FPCI register layout, clock/reset topology, aligned MMIO access, SoC-specific quirks, asynchronous codec probing, and runtime/system power management.

## Important APIs/Data Structures
- `struct hda_tegra_soc` captures per-SoC differences: reset/clock presence, input-stream capability, always-on behavior, and whether IPFS initialization is required.
- `struct hda_tegra` embeds `struct azx`, device pointer, reset/clock arrays, MMIO base, probe work, and SoC data.
- `hda_tegra_init()` programs IPFS/FPCI access, BAR0, bus mastering, and interrupt mask registers.
- `hda_tegra_first_init()` maps resources, requests IRQ, handles stream counts and Tegra194 SDO override, allocates streams/pages, initializes the chip, detects codecs, and names the card.
- `hda_tegra_probe_work()` performs runtime-active initialization, codec probe/configuration, card registration, and power-save setup.

## Control Flow
`hda_tegra_probe()` obtains SoC match data, creates an ALSA card, builds the required reset and clock arrays based on SoC capabilities, initializes the shared HDA controller through `hda_tegra_create()`, enables runtime PM, and schedules async probe work. The work item takes an active runtime PM guard, runs first initialization, probes codecs, configures them, registers the card, marks the chip running, and applies the `power_save` module parameter. Runtime suspend enables wake events, stops the chip, enters link reset, and disables clocks. Runtime resume asserts/deasserts reset before initial run, or reinitializes the chip and disables wake events when already running.

## Dependencies
The file depends on platform device and device-tree matching, clock/reset frameworks, runtime PM, IRQ/MMIO APIs, ALSA card lifecycle, and shared HDA controller helpers. It also depends on aligned MMIO support selected by the Tegra Kconfig option.

## Integration Points
Device-tree compatible strings select SoC data for `nvidia,tegra30-hda`, `nvidia,tegra194-hda`, `nvidia,tegra234-hda`, and `nvidia,tegra264-hda`. The shared HDA core is used through `azx_bus_init()`, `azx_init_streams()`, `azx_alloc_stream_pages()`, `azx_init_chip()`, `azx_probe_codecs()`, and `azx_codec_configure()`. Card naming pulls `nvidia,model` from device tree when present.

## Risks
SoC capability flags must match hardware and device-tree bindings; wrong reset/clock membership can prevent resume or probe. Tegra194 requires a GCAP SDO-line workaround, and Tegra30 applies an `sdo_limit`; removing either can break playback configurations. Async probe means remove/free must cancel work before releasing resources. For SoCs without input streams, capture stream count is forced to keep playback descriptor offsets correct.

## Test/Build Signals
Build requires `CONFIG_SND_HDA_TEGRA` and aligned MMIO support. Runtime signals include successful reset/clock acquisition, MMIO mapping at BAR0 offset, IRQ request, nonzero codec mask, card longname with address/IRQ, and working runtime suspend/resume with stable jack behavior. Tegra194 should log the SDO override.
