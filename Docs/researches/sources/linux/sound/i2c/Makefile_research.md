# Research: sources/linux/sound/i2c/Makefile

## Purpose
This Makefile wires the top-level ALSA I2C support objects and chip helper modules into the kernel build.

## Important APIs/Data Structures
It defines composite objects `snd-i2c-y := i2c.o`, `snd-cs8427-y := cs8427.o`, and `snd-tea6330t-y := tea6330t.o`. It also descends into `other/` whenever `CONFIG_SND` is enabled.

## Control Flow
Kbuild evaluates the `obj-*` lines based on selected sound-card drivers. `CONFIG_SND_INTERWAVE_STB` builds `snd-tea6330t.o` and `snd-i2c.o`; `CONFIG_SND_ICE1712` builds `snd-cs8427.o` and `snd-i2c.o`; `CONFIG_SND_ICE1724` builds `snd-i2c.o`.

## Dependencies
The dependencies are Kconfig symbols rather than C includes. The objects correspond to source files in this directory and the subordinate `other/` directory.

## Integration Points
Legacy ALSA PCI/ISA sound-card drivers select these helper modules when they need bit-banged I2C, CS8427 S/PDIF control, or TEA6330T mixer control.

## Risks
Incorrect object lists would produce missing symbols for card drivers or unnecessary modules. Because helper modules are tied to card Kconfig symbols, changing a driver dependency must be mirrored here.

## Test/Build Signals
Build signals are object inclusion in kernel/module builds for `SND_INTERWAVE_STB`, `SND_ICE1712`, and `SND_ICE1724`. Link success confirms helper symbols are available.
