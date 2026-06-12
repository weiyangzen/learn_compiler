# Research: sources/linux/sound/mips/Kconfig

## Purpose
This Kconfig file defines the MIPS ALSA sound driver menu and configuration symbols for SGI O2, SGI HAL2, and Nintendo 64 audio support.

## Important APIs and Data Structures
The configuration symbols are `SND_MIPS`, `SND_SGI_O2`, `SND_SGI_HAL2`, and `SND_N64`. `SND_SGI_O2` and `SND_SGI_HAL2` are tristate ALSA drivers that select `SND_PCM`; `SND_N64` is a bool driver that depends on built-in ALSA (`SND=y`) and also selects `SND_PCM`.

## Control Flow
Kconfig exposes `SND_MIPS` only on `MIPS`, defaulting it to enabled. If `SND_MIPS` is selected, users can enable SGI O2 on `SGI_IP32`, SGI HAL2 on `SGI_HAS_HAL2`, or N64 audio on `MACH_NINTENDO64 && SND=y`.

## Dependencies
The file depends on architecture symbols supplied elsewhere in the kernel tree: `MIPS`, `SGI_IP32`, `SGI_HAS_HAL2`, `MACH_NINTENDO64`, and `SND`. It pulls in ALSA PCM support with `select SND_PCM`.

## Integration Points
The symbols feed `sources/linux/sound/mips/Makefile`, which maps them to `snd-sgi-o2.o`, `snd-sgi-hal2.o`, and `snd-n64.o`. They also control whether platform drivers for the corresponding MIPS systems are compiled.

## Risks
Incorrect dependencies could expose drivers on systems without the necessary platform registers or prevent valid hardware from building. `SND_N64` being `bool` and depending on `SND=y` is intentional because the driver uses init-only platform probing with no module unloading path.

## Test and Build Signals
Configuration tests should show the menu only under MIPS. Enabling each symbol should compile its matching object from the MIPS Makefile and select PCM support. Bad signals include visible options on unsupported architectures or unresolved platform symbols during build.
