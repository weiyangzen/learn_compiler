# Research: sources/linux/sound/parisc/Kconfig

## Purpose

`sound/parisc/Kconfig` defines the ALSA configuration menu for PA-RISC GSC sound devices. In this subset it exposes the `SND_GSC` menu and the `SND_HARMONY` tristate option for Harmony/Vivace audio hardware.

## Important APIs and Data Structures

- `menuconfig SND_GSC`: top-level boolean menu for GSC sound devices, dependent on `GSC`, defaulting to enabled when the dependency is present.
- `config SND_HARMONY`: tristate driver symbol for the Harmony/Vivace sound chip.
- `SND_HARMONY` selects `SND_PCM`, making the ALSA PCM layer a required dependency when this driver is built.

## Control Flow

Kconfig presents `SND_GSC` only when the architecture/platform has `GSC`. If `SND_GSC` is enabled, the nested `SND_HARMONY` option becomes available as built-in, module, or disabled. Selecting Harmony automatically selects PCM support.

## Dependencies

The file depends on the broader kernel Kconfig system and symbols `GSC`, `SND`, and `SND_PCM`. The text identifies the hardware as PA-RISC GSC workstation audio commonly provided by the Lasi multifunction IC.

## Integration Points

`SND_HARMONY` feeds `sound/parisc/Makefile`, which builds `snd-harmony.o` from `harmony.o`. The selected `SND_PCM` dependency supports the PCM callbacks implemented in `harmony.c`.

## Risks

Because `SND_GSC` defaults to `y` when `GSC` is present, PA-RISC configurations may expose this menu by default. Missing or incorrect `select SND_PCM` would break `harmony.c` because it directly uses ALSA PCM APIs. The option does not declare extra architecture guards beyond `GSC`, so build coverage relies on the surrounding `sound/parisc` inclusion path.

## Test/Build Signals

Build signals include `CONFIG_SND_GSC=y` exposing the menu, `CONFIG_SND_HARMONY=m` producing a module build, and `CONFIG_SND_HARMONY=y` linking the driver built-in. Configuration checks should show `CONFIG_SND_PCM` selected whenever Harmony is enabled.
