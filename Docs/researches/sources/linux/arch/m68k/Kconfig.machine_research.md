# Research: sources/linux/arch/m68k/Kconfig.machine

## Purpose
Defines machine and board selections for classic m68k and non-MMU/ColdFire variants, plus RAM/ROM layout parameters used by early boot.

## Important APIs/Data Structures
Important symbols for this subset include `AMIGA`, `ATARI`, `APOLLO`, `PILOT3`, `UCSIMM`, `UCDIMM`, `DRAGEN2`, `DIRECT_IO_ACCESS`, `INIT_LCD`, `MEMORY_RESERVE`, `RAMBASE`, `RAMSIZE`, `VECTORBASE`, `ROM`, `ROMVEC`, `ROMSTART`, `RAMKERNEL`, and `ROMKERNEL`.

## Control Flow
Users first choose machine support, then board-specific options, then low-level memory and ROM layout parameters for non-MMU or ColdFire builds. These values directly shape the behavior of `head.S`, `romvec.S`, and platform directory selection.

## Dependencies
Depends on CPU-family selections from `Kconfig.cpu` and feeds both build logic and compile-time constants into the arch sources.

## Integration Points
This fragment is the primary configuration input for nearly every file in the listed subset. It determines which platform directories build and supplies the memory constants consumed by 68000 early assembly.

## Risks
Wrong address defaults or incompatible board selections can produce images that build cleanly but fail instantly at boot. Because many options are hex/int parameters, user misconfiguration is a significant risk.

## Test/Build Signals
Signals are coherent menu visibility, correct linker/boot constants, and successful boot for selected machines. ROM-vs-RAM kernel modes are especially important to validate.
