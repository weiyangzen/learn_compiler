# Research: sources/linux/sound/soc/atmel/atmel_ssc_dai.h

## Purpose
This header defines the public and private SSC DAI constants and state structures shared by Atmel SSC machine drivers and `atmel_ssc_dai.c`.

## Important APIs and Data Structures
It defines clock/divider IDs `ATMEL_SYSCLK_MCK`, `ATMEL_SSC_CMR_DIV`, `ATMEL_SSC_TCMR_PERIOD`, and `ATMEL_SSC_RCMR_PERIOD`; direction masks; SSC bit-field values omitted from `<linux/atmel-ssc.h>`; and `START_DELAY`. `struct atmel_ssc_state` stores suspend/resume register snapshots. `struct atmel_ssc_info` tracks one SSC's name, `ssc_device`, active directions, initialization, DAI format, dividers, forced-divider mask, DMA params, saved state, and master clock rate. Public APIs are `atmel_ssc_set_audio()` and `atmel_ssc_put_audio()`.

## Control Flow
The header has no executable flow. Machine drivers allocate/release SSC audio ownership through the exported APIs; the implementation uses the constants and state structures during startup, hw_params, trigger, and PM callbacks.

## Dependencies
It includes Linux types, Atmel SSC definitions, and `atmel-pcm.h` for DMA parameter linkage.

## Integration Points
`atmel_wm8904.c` includes this header to claim an SSC controller by device-tree alias. `atmel_ssc_dai.c` uses all field constants and structures for hardware programming.

## Risks
The header comment terminator says `_AT91_SSC_DAI_H` while the guard is `_ATMEL_SSC_DAI_H`, a cosmetic mismatch. Static implementations assume a small fixed SSC ID range, so callers must pass valid aliases.

## Test and Build Signals
Build signals are correct inclusion by SSC implementation and machine drivers. Runtime signals are successful SSC claim/release and stable state tracking across simultaneous playback/capture and suspend/resume.
