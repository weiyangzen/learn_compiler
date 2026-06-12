# Research: sources/linux/arch/m68k/atari/Makefile

## Purpose
Selects the Atari platform object files and optional keyboard/NVRAM pieces for the m68k build.

## Important APIs/Data Structures
Uses `obj-y` for `config.o time.o debug.o ataints.o stdma.o atasound.o stram.o`, `obj-$(CONFIG_ATARI_KBD_CORE)` for `atakeyb.o`, and `obj-$(CONFIG_NVRAM:m=y)` for `nvram.o`.

## Control Flow
There is no runtime logic. Build-time selection includes the core Atari platform and conditionally adds keyboard core and NVRAM support.

## Dependencies
Depends on `CONFIG_ATARI`, `CONFIG_ATARI_KBD_CORE`, and `CONFIG_NVRAM`.

## Integration Points
This file governs which Atari implementation files from the listed subset participate in the build.

## Risks
The unusual `CONFIG_NVRAM:m=y` condition means `nvram.o` is built when the common NVRAM option resolves to built-in or module in a specific way; that subtlety can confuse maintenance.

## Test/Build Signals
Signals are the presence of the expected object files in an Atari build and the conditional appearance of keyboard and NVRAM support.
