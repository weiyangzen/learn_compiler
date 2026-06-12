# Research: sources/linux/sound/soc/sof/Makefile

## Purpose
Builds the SOF core modules and selects optional objects for IPC implementations, client support, compressed streams, bus enumeration, debug clients, nocodec, and platform subdirectories.

## Important APIs/Data Structures
Object aggregates include `snd-sof-y`, `snd-sof-pci-y`, `snd-sof-acpi-y`, `snd-sof-of-y`, `snd-sof-probes-y`, `snd-sof-nocodec-y`, and `snd-sof-utils-y`.

## Control Flow
Base `snd-sof-y` always includes core, loader, IPC, PCM, PM, debug, topology, control, trace, audio, stream IPC, and firmware profile files. IPC3/IPC4 conditionals append their protocol-specific implementations. `obj-$(CONFIG_...)` lines emit modules and recurse into platform directories.

## Dependencies
Driven by the symbols defined in `sof/Kconfig` and platform Kconfig files.

## Integration Points
AMD and i.MX platform modules enter through `obj-$(CONFIG_SND_SOC_SOF_AMD_TOPLEVEL) += amd/` and `obj-$(CONFIG_SND_SOC_SOF_IMX_TOPLEVEL) += imx/`.

## Risks
Missing a conditional object can produce unresolved symbols only for particular IPC/debug configurations.

## Test/Build Signals
Successful builds should produce `snd-sof`, optional bus modules, optional debug/client modules, and selected platform modules matching the Kconfig state.
