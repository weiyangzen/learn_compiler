# Research: sources/linux/sound/pci/cs46xx/cs46xx_lib.h

## Purpose

This header exposes common CS46xx register helpers, buffer/region constants, DSP period constraints, SCB attachment constants, and cross-file function prototypes shared by the core driver, SPOS implementation, and SCB helper code.

## Important APIs/Data Structures

- Region size constants define BA0 and BA1 data/program/register windows.
- `CS46XX_MIN_PERIOD_SIZE`, `CS46XX_MAX_PERIOD_SIZE`, and `CS46XX_FRAGS` define PCM period constraints, with different behavior under `CONFIG_SND_CS46XX_NEW_DSP`.
- `SCB_NO_PARENT`, `SCB_ON_PARENT_NEXT_SCB`, and `SCB_ON_PARENT_SUBLIST_SCB` define how newly created SCBs attach to an existing DSP graph.
- Inline MMIO helpers split a logical register address into bank and offset for BA1 windows, while BA0 helpers address BA0 directly.
- Prototypes cover SPOS lifecycle, firmware module loading, symbol lookup, proc registration, BA1 download/clear, SPDIF and capture toggles, DSP SCB factory functions, PCM channel creation/destruction/linking, SRC link control, IEC958 open/close hooks, period setters, and volume setters.

## Control Flow

The header has no direct control flow, but it defines the callable interface between `cs46xx_lib.c`, `dsp_spos.c`, and SCB construction helpers. `cs46xx_lib.c` calls high-level DSP functions during DSP start, PCM setup, mixer callbacks, and resume. `dsp_spos.c` calls low-level download/clear helpers and SCB factory functions declared here.

## Dependencies

The inline MMIO helpers require `struct snd_cs46xx` to have populated `region.idx[]` and `region.name.ba0` mappings. Prototypes reference local DSP descriptor types from `cs46xx_dsp_spos.h` and ALSA/kernel types such as `struct snd_card`, `u16`, and `u32`, normally supplied through `cs46xx.h` and surrounding includes.

## Integration Points

The file is the local ABI for the CS46xx driver subset. `cs46xx_lib.c` includes it for MMIO helpers and public DSP/SCB prototypes. `dsp_spos.c` includes it to download firmware segments, write DSP registers indirectly, and create graph nodes. Other CS46xx files, especially SCB-library code in the same directory, are expected to implement or consume many of these factory functions.

## Risks

- The inline helpers index `chip->region.idx[bank + 1]`; invalid bank values or uninitialized mappings turn logical register mistakes into wrong MMIO accesses.
- Period-size constants differ dramatically between old and new DSP builds, so ALSA constraints must match the active DSP implementation.
- The header declares `cs46xx_dsp_create_codec_in_scb()` twice, which is harmless for matching prototypes but increases maintenance risk.
- Several no-proc macros expand to empty expressions, so callers must not rely on return values from proc init/done in non-proc builds.
- SCB parent attachment constants are plain integers; mismatched values can corrupt graph links at runtime.

## Test/Build Signals

Build coverage should include all configs that change prototypes or macros: new/old DSP, procfs on/off, and PM sleep on/off. Runtime signals include correct MMIO region mapping during `snd_cs46xx_create()`, successful BA1 download/clear operations, and successful linkage between `cs46xx_lib.c`, `dsp_spos.c`, and SCB helper implementations.
