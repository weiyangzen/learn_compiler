# Research: sources/linux/sound/oss/dmasound/Kconfig

## Purpose
This Kconfig file defines legacy OSS DMA sound driver options for Atari, Amiga Paula, and Q40 hardware, plus the shared hidden `DMASOUND` core symbol.

## Important APIs and Data Structures
The configuration symbols are `DMASOUND_ATARI`, `DMASOUND_PAULA`, `DMASOUND_Q40`, and `DMASOUND`. The three platform symbols are tristate user-visible options that depend on their architecture/platform symbols and `SOUND`; each selects the hidden `DMASOUND` symbol. `DMASOUND` itself selects `SOUND_OSS_CORE`.

## Control Flow
Kconfig exposes each platform option only on matching hardware: Atari requires `ATARI`, Paula requires `AMIGA`, and Q40 requires `Q40`. Selecting any of them pulls in the common dmasound core and OSS core support.

## Dependencies
This file depends on architecture symbols `ATARI`, `AMIGA`, and `Q40`, the legacy `SOUND` framework, and `SOUND_OSS_CORE` for OSS device support.

## Integration Points
The symbols feed `sources/linux/sound/oss/dmasound/Makefile`, which builds `dmasound_core.o` plus the selected machine backend. The help text describes Sun-like `/dev/audio` and Linux/i386-compatible OSS behavior.

## Risks
Because these are legacy OSS drivers, enabling them on the wrong architecture would fail at build or runtime due to missing hardware register definitions. Multiple platform selections can each include `dmasound_core.o`, so build integration relies on Kbuild resolving the selected object list as intended.

## Test and Build Signals
Configuration success is seeing options appear only for matching platforms. Build success is compilation of `dmasound_core.o` and the selected backend. Runtime success depends on OSS device creation and backend hardware detection. Bad signals include missing `SOUND_OSS_CORE`, unresolved architecture symbols, or backend `-ENODEV` on valid hardware.
