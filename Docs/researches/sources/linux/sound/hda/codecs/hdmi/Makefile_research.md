# Research: sources/linux/sound/hda/codecs/hdmi/Makefile

## Purpose

This Makefile builds the HD-audio HDMI/DisplayPort codec drivers. It defines the object composition for the generic HDMI codec, simple HDMI codec, and vendor-specific HDMI codec modules, then connects those objects to the Kconfig symbols from the HDMI codec configuration menu.

## Important APIs and Data Structures

The build variables are the important interface:

- `subdir-ccflags-y += -I$(src)/../../common` adds the shared HDA common include path for all objects in this directory.
- `snd-hda-codec-hdmi-y := hdmi.o eld.o` builds the generic HDMI codec from the main HDMI implementation plus ELD helpers.
- `snd-hda-codec-simplehdmi-y := simplehdmi.o` builds the simple HDMI implementation.
- `snd-hda-codec-intelhdmi-y := intelhdmi.o` builds the Intel wrapper/driver.
- `snd-hda-codec-atihdmi-y := atihdmi.o` builds the AMD/ATI wrapper/driver.
- `snd-hda-codec-nvhdmi-y := nvhdmi.o` builds the recent Nvidia wrapper/driver.
- `snd-hda-codec-nvhdmi-mcp-y := nvhdmi-mcp.o` builds the legacy Nvidia MCP driver.
- `snd-hda-codec-tegrahdmi-y := tegrahdmi.o` builds the Tegra HDMI driver.

The `obj-$(CONFIG_...) += ...` lines map Kconfig selections to the corresponding composite object names.

## Control Flow

Kbuild evaluates each `obj-$(CONFIG_*)` line. If a symbol is `y`, the target is built into the kernel. If it is `m`, the target is built as a module. If it is unset, the target is omitted.

Composite object variables define which `.o` files are linked into each target. For example, enabling `CONFIG_SND_HDA_CODEC_HDMI_GENERIC` builds `snd-hda-codec-hdmi.o` from `hdmi.o` and `eld.o`. Enabling `CONFIG_SND_HDA_CODEC_HDMI_ATI` builds `snd-hda-codec-atihdmi.o` from `atihdmi.o`; the Kconfig symbol separately selects generic HDMI support so the shared HDMI core is available too.

## Dependencies

The Makefile depends on Kconfig symbols defined in the sibling HDMI Kconfig file. It also depends on the source files named in the composite variables and on headers reachable through the directory's normal include paths plus `../../common`.

The generic HDMI target directly depends on `eld.o`, so ELD helper code is linked with the generic HDMI codec implementation rather than as a separate module target.

## Integration Points

This file is the build integration point between HDMI codec configuration and compiled Linux objects. It ensures the AMD/ATI source file `atihdmi.c` becomes `snd-hda-codec-atihdmi.o` when `CONFIG_SND_HDA_CODEC_HDMI_ATI` is selected, and that `eld.c` is included in the generic HDMI target selected by vendor drivers that need generic HDMI support.

It also exposes module/object names that must align with module metadata and imports in the corresponding source files.

## Risks

Any mismatch between Kconfig `select` relationships and Makefile object mappings can produce missing symbols at link time or missing driver support at runtime. If generic HDMI code starts requiring more companion objects, `snd-hda-codec-hdmi-y` must be updated.

The common include path is shared by every file in this directory. Removing or changing it can break source files that include common HDA headers indirectly by local include names.

Composite target names are part of build and module naming expectations. Renaming them requires coordinated changes to configuration, module loading assumptions, and potentially packaging.

## Test and Build Signals

Build signals are straightforward: each HDMI Kconfig symbol should produce exactly the intended target in built-in and module configurations. A focused matrix should verify generic, simple, Intel, AMD/ATI, Nvidia, Nvidia MCP, and Tegra builds.

Link-time success validates that vendor modules can resolve symbols from the generic or simple HDMI implementations selected by Kconfig. Runtime module listing or driver registration confirms that selected modules are built and loadable with their declared HDA device tables.
