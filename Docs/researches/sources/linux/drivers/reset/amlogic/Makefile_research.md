# Research: sources/linux/drivers/reset/amlogic/Makefile

## Purpose
This Makefile maps Amlogic reset Kconfig symbols to object files.

## Important APIs/data structures
The file contains four object assignments: `RESET_MESON` builds `reset-meson.o`, `RESET_MESON_AUX` builds `reset-meson-aux.o`, `RESET_MESON_COMMON` builds `reset-meson-common.o`, and `RESET_MESON_AUDIO_ARB` builds `reset-meson-audio-arb.o`.

## Control flow
Kbuild includes each object when its corresponding symbol is enabled. Tristate values determine whether the object is linked built-in or as a module.

## Dependencies
The dependency logic lives in `amlogic/Kconfig`; this Makefile assumes those symbols have already selected required infrastructure such as regmap or auxiliary bus support.

## Integration points
It connects the shared Meson reset implementation with concrete platform, auxiliary, and audio arbiter drivers.

## Risks
The common object is only built when `CONFIG_RESET_MESON_COMMON` is set. Any consumer that forgets to select it would fail at link time because shared Meson symbols are provided there.

## Test/build signals
Kbuild object presence is the only build signal. Enabling all Amlogic reset symbols should produce four object files from this directory.
