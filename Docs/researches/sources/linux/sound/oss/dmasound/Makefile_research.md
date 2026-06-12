# Research: sources/linux/sound/oss/dmasound/Makefile

## Purpose
This Makefile connects legacy OSS dmasound platform options to the common dmasound core and platform backend objects.

## Important APIs and Data Structures
The Kbuild rules append `dmasound_core.o` plus one backend object for each enabled platform: `dmasound_atari.o`, `dmasound_paula.o`, or `dmasound_q40.o`.

## Control Flow
When a platform config symbol is enabled, Kbuild compiles the common core and the corresponding machine driver into the kernel or module according to the tristate setting.

## Dependencies
The file depends on the Kconfig symbols `CONFIG_DMASOUND_ATARI`, `CONFIG_DMASOUND_PAULA`, and `CONFIG_DMASOUND_Q40`, and on the local C source files named in the object lists.

## Integration Points
This file is the build bridge for the OSS dmasound subsystem. The platform backend supplies a `MACHINE` description consumed by the shared core in `dmasound_core.o`.

## Risks
The common object appears in each selected platform object list. If multiple dmasound platform drivers are selected in an unsupported build combination, duplicate inclusion must be handled by Kbuild/module organization. Wrong object names would prevent backend registration or leave the core without a machine implementation.

## Test and Build Signals
Build checks should show `dmasound_core.o` compiled with the selected backend. Link errors around `dmasound_init`, `dmasound_deinit`, or backend-specific machine hooks indicate incorrect object selection.
