# Research: sources/linux/arch/m68k/Kconfig.devices

## Purpose
Declares platform-device and character-device options specific to m68k machines.

## Important APIs/Data Structures
Defines `HEARTBEAT`, `PROC_HARDWARE`, `NATFEAT`, `NFBLOCK`, `NFCON`, `NFETH`, `ATARI_ETHERNAT`, `ATARI_ETHERNEC`, `ATARI_DSP56K`, `AMIGA_BUILTIN_SERIAL`, `HPDCA`, `HPAPCI`, and `SERIAL_CONSOLE`.

## Control Flow
Kconfig exposes platform device choices under MMU builds, then character-device options. These symbols later gate platform registration code and driver visibility.

## Dependencies
Depends on machine-specific symbols and common subsystem symbols such as `PROC_FS`, `TTY`, `ETHERNET`, and `BLOCK`.

## Integration Points
Directly affects this subset: `HEARTBEAT` toggles LED hook installation in Amiga/Apollo/Atari config files, `ATARI_ETHERNAT` and `ATARI_ETHERNEC` drive Atari platform-device code, and `AMIGA_BUILTIN_SERIAL`/`SERIAL_CONSOLE` align with Amiga serial support.

## Risks
These options often appear harmless but activate extra IRQ lines, platform devices, or persistent `/proc` interfaces. Incorrect dependencies can expose impossible device combinations or hide required support.

## Test/Build Signals
The main signals are whether platform device objects compile and whether the corresponding devices or `/proc/hardware` output appear at runtime.
