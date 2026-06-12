# Research: sources/linux/sound/soc/sof/intel/Makefile

## Purpose
This Makefile maps Intel SOF Kconfig symbols to concrete object groups. It defines reusable HDA common, HDA generic, HDA codec, Atom, ACPI, and PCI platform modules, then binds each platform generation to its PCI or ACPI probe object plus the generation-specific operation file.

## Important APIs/Data Structures
The important structures are Kbuild object lists. `snd-sof-intel-hda-common-y` aggregates HDA loader, stream, trace, DSP, IPC, controller, PCM, DAI, bus, telemetry, and tracepoint objects. `snd-sof-intel-hda-generic-y` combines `hda.o` and `hda-common-ops.o`. Platform bundles such as `snd-sof-pci-intel-apl-y`, `snd-sof-pci-intel-cnl-y`, and `snd-sof-acpi-intel-byt-y` pair bus matching code with hardware operation code.

## Control Flow
Kbuild first expands per-module `*-y` lists and then uses `obj-$(CONFIG_...)` to include or exclude each module. HDA common is built behind `CONFIG_SND_SOC_SOF_HDA_COMMON`; the codec shim is built behind `CONFIG_SND_SOC_SOF_HDA`; ACPI Baytrail/Broadwell objects are built behind their ACPI platform symbols; PCI generations are built behind their generation helpers.

## Dependencies
The Makefile depends directly on the symbols declared in the Kconfig file. It assumes that common helper objects such as `hda-loader.o`, `hda-dsp.o`, `hda-ipc.o`, `hda-dai.o`, and `hda-dai-ops.o` provide exported symbols used by generation-specific files such as `apl.o`, `cnl.o`, and `skl.o`.

## Integration Points
The object group boundaries align with module namespaces used in the source files. For example, `atom.o` is the shared implementation for Baytrail and Merrifield-family endpoint helpers, while `hda-common-ops.o` publishes `sof_hda_common_ops` for HDA-based platforms to copy and specialize.

## Risks
The Makefile is a central coupling point: moving a symbol between files or adding an exported helper requires updating the correct object group. A platform object can compile only if its shared helper module is selected by Kconfig and included by this file. Optional additions such as `hda-probes.o` are easy to omit from coverage because they are appended conditionally.

## Test/Build Signals
Useful build signals are whether enabling platform configs produces the intended module names: `snd-sof-acpi-intel-byt`, `snd-sof-acpi-intel-bdw`, `snd-sof-intel-hda-common`, `snd-sof-intel-hda-generic`, and the `snd-sof-pci-intel-*` generation modules. Namespace import/export errors during module builds indicate mismatches between these object lists and the C files.
