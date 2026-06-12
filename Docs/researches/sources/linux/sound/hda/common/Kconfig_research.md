# Research: sources/linux/sound/hda/common/Kconfig

## Purpose

`Kconfig` defines the common ALSA HD-audio codec feature switches that sit under `SND_HDA`. It does not select individual codec vendor drivers; instead it controls shared codec infrastructure such as PCM support, jack handling, hwdep/debug access, dynamic reconfiguration, digital beep input, patch loading, power-save defaults, mixer-control device IDs, and default PCM buffer preallocation.

## Important APIs and Data Structures

- `config SND_HDA` is a tristate umbrella symbol that selects `SND_PCM`, `SND_VMASTER`, `SND_JACK`, and `SND_HDA_CORE`.
- `SND_HDA_HWDEP` enables the hwdep interface used for out-of-band codec communication and debugging.
- `SND_HDA_RECONFIG` enables dynamic codec reconfiguration support used by patch loading and optional manual sysfs/hwdep workflows.
- `SND_HDA_INPUT_BEEP` and `SND_HDA_INPUT_BEEP_MODE` gate the input-layer digital beep device and its default enabled state.
- `SND_HDA_PATCH_LOADER` selects `FW_LOADER` and `SND_HDA_RECONFIG` so pseudo-firmware patch files can override BIOS codec setup.
- `SND_HDA_POWER_SAVE_DEFAULT`, `SND_HDA_CTL_DEV_ID`, and `SND_HDA_PREALLOC_SIZE` provide policy defaults consumed by the broader HDA driver stack.

## Control Flow

Kconfig evaluates `SND_HDA` first, then exposes the nested options only when the common HDA codec layer is enabled. Feature symbols selected here are later consumed by the Makefile and C sources: for example `SND_HDA_INPUT_BEEP` causes `beep.o` to be linked, while `SND_HDA_HWDEP` causes `hwdep.o` to be linked.

## Dependencies

This file depends on ALSA core Kconfig symbols such as `SND_PCM`, `SND_VMASTER`, `SND_JACK`, `SND_HDA_CORE`, `SND_HWDEP`, and `SND_DMA_SGBUF`, plus generic kernel symbols `INPUT`, `FW_LOADER`, and `PM`. `SND_HDA_CTL_DEV_ID` is restricted to `SND_HDA_INTEL`.

## Integration Points

The symbols here integrate with `sources/linux/sound/hda/common/Makefile`, common codec files such as `beep.c`, and higher-level HDA controller or codec drivers that inspect options such as beep mode, reconfiguration, patch loading, and power-save defaults.

## Risks

Incorrect dependencies can expose unusable options, omit required objects, or create link failures. Defaults also carry user-visible behavior: disabling beep mode, changing power-save timeout, enabling legacy mixer device IDs, or changing preallocated buffer size can affect compatibility with old user space and audio stacks.

## Test and Build Signals

Useful build signals are `.config` contents and Kbuild object lists. With `CONFIG_SND_HDA_INPUT_BEEP=y`, `beep.o` should be included in `snd-hda-codec-y`; with `CONFIG_SND_HDA_HWDEP=y`, `hwdep.o` should be included. Menuconfig should show these options only under enabled `SND_HDA`, and `SND_HDA_PATCH_LOADER` should pull in firmware loader support.
