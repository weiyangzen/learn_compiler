# Research: sources/linux/sound/hda/controllers/Kconfig

## Purpose
This Kconfig fragment defines the selectable HD-audio controller front ends that sit above the shared HDA controller/common core: PCI Intel-compatible controllers, NVIDIA Tegra platform controllers, CIX IPBLOQ platform controllers, and ACPI-advertised HDA platform controllers.

## Important APIs/Data Structures
- `SND_HDA_INTEL` is a tristate PCI controller option that selects `SND_HDA` and `SND_INTEL_DSP_CONFIG`.
- `SND_HDA_TEGRA` is a tristate Tegra SoC controller option that selects `SND_HDA` and `SND_HDA_ALIGNED_MMIO`.
- `SND_HDA_CIX_IPBLOQ` is a tristate CIX controller option, available for `ARCH_CIX` or compile testing, and selects aligned MMIO support.
- `SND_HDA_ACPI` is a tristate ACPI platform controller option that selects `SND_HDA`.

## Control Flow
There is no runtime control flow; the file controls build-time inclusion. Selecting one of these symbols causes the corresponding object in the controller Makefile to be linked as built-in or module, and the `select` lines ensure the required shared HDA support is enabled.

## Dependencies
The options depend on platform capabilities: PCI sound support for Intel-compatible controllers, Tegra architecture for the Tegra driver, CIX architecture or compile testing for CIX, and ACPI for ACPI platform controllers. All options depend indirectly on core ALSA HDA support through `select SND_HDA`.

## Integration Points
This file integrates with `sources/linux/sound/hda/controllers/Makefile`, which maps each symbol to a module object. It also integrates with `sources/linux/sound/hda/core/Kconfig` through selected lower-level symbols such as aligned MMIO and Intel DSP configuration.

## Risks
The use of `select` forces dependencies rather than asking the user to enable them directly, so incorrect dependency modeling can create unexpected build combinations. Platform controller options with `COMPILE_TEST` may build without real hardware coverage. `SND_HDA_INTEL` selecting DSP configuration is important for avoiding legacy HDA binding on systems better served by DSP/SOF drivers; removing that link would change probe arbitration.

## Test/Build Signals
Build coverage is visible through generated modules `snd-hda-intel`, `snd-hda-tegra`, `snd-hda-cix-ipbloq`, and `snd-hda-acpi`. Kconfig checks should confirm dependencies appear only on supported architectures or under compile testing and that selecting each option pulls in the shared HDA core.
