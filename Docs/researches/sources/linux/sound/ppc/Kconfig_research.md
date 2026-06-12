# Research: sources/linux/sound/ppc/Kconfig

## Purpose
This file defines the PowerPC ALSA sound configuration menu and options for legacy PowerMac onboard audio and PS3 audio support.

## Important APIs/Data Structures
- `menuconfig SND_PPC` gates PowerPC-specific sound devices and depends on `PPC`.
- `config SND_POWERMAC` enables the `snd-powermac` driver and selects `SND_PCM` and `SND_VMASTER`.
- `config SND_POWERMAC_AUTO_DRC` controls automatic DRC toggling for Tumbler/Snapper and depends on `SND_POWERMAC`.
- `config SND_PS3` enables the `snd_ps3` driver, depends on `PS3_PS3AV`, selects `SND_PCM`, and defaults to module.
- `config SND_PS3_DEFAULT_START_DELAY` provides the default silence insertion delay in milliseconds for PS3 startup.

## Control Flow
Kconfig evaluation first enables the PowerPC sound menu only on PPC builds. Selecting the PowerMac or PS3 options controls which objects the Makefile includes and which conditional code paths compile.

## Dependencies
The PowerMac driver requires I2C, input, and PowerMac platform support. The PS3 driver requires the PS3 AV subsystem. Both select ALSA PCM support because their runtime code creates PCM devices.

## Integration Points
`sources/linux/sound/ppc/Makefile` consumes `CONFIG_SND_POWERMAC` and `CONFIG_SND_PS3`. `snd_ps3.c` reads `CONFIG_SND_PS3_DEFAULT_START_DELAY` through its module parameter default, and PowerMac codec files are compiled into `snd-powermac` when selected.

## Risks
Incorrect dependencies can expose build failures on unsupported architectures or omit required subsystems. The default PS3 module setting can surprise built-in-only configurations unless explicitly changed.

## Test/Build Signals
Signals include successful `oldconfig/menuconfig` visibility on PPC, `snd-powermac` built only when its platform dependencies are met, `snd_ps3` built when PS3 AV is present, and no unresolved symbols from omitted selected subsystems.
