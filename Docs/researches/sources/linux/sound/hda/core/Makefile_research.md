# Research: sources/linux/sound/hda/core/Makefile

## Purpose
This Makefile defines how the shared HD-audio core, optional component/i915 support, extended core, and Intel DSP helper modules are assembled by kbuild.

## Important APIs/Data Structures
- `snd-hda-core-y` aggregates base core objects: bus type, bus, device, sysfs, regmap, controller, stream, array, and HDMI channel-map support.
- `trace.o` is always added to the base core, with `CFLAGS_trace.o := -I$(src)` for trace header resolution.
- `snd-hda-core-$(CONFIG_SND_HDA_COMPONENT)` adds `component.o`.
- `snd-hda-core-$(CONFIG_SND_HDA_I915)` adds `i915.o`.
- `obj-$(CONFIG_SND_HDA_EXT_CORE) += ext/` descends into the extended core directory.
- `snd-intel-dspcfg-y` and `snd-intel-sdw-acpi-y` define Intel DSP and SoundWire ACPI helper modules.

## Control Flow
The Makefile has build-time control flow through kbuild conditionals. Enabling a Kconfig symbol includes the matching objects or subdirectory, and module/built-in status follows the symbol value.

## Dependencies
The object lists correspond to symbols in `core/Kconfig`. The base core requires `REGMAP` through `SND_HDA_CORE`. Optional component/i915 objects depend on their Kconfig booleans, and Intel helper objects depend on `SND_INTEL_DSP_CONFIG`, `SND_INTEL_NHLT`, and `SND_INTEL_SOUNDWIRE_ACPI`.

## Integration Points
Controller drivers select the symbols that cause this Makefile to build shared support. `controllers/intel.c` relies on `snd-intel-dspcfg` for probe arbitration. Extended HDA controller users rely on the `ext/` subdirectory being included when `SND_HDA_EXT_CORE` is enabled.

## Risks
The base object list is a central link contract for exported HDA APIs; omitting an object can produce unresolved symbols in codec/controller drivers. Trace include flags must stay synchronized with local trace headers. Conditional object additions must match Kconfig dependencies to avoid compiling code without required DRM/component/i915 interfaces.

## Test/Build Signals
Useful build signals are successful linkage of `snd-hda-core`, inclusion of `component.o`/`i915.o` only under their symbols, successful descent into `ext/`, and successful linkage of `snd-intel-dspcfg` with or without `intel-nhlt.o` depending on configuration.
