# Research: sources/linux/sound/sh/aica.h

## Purpose
This header defines the hardware constants and private data structures shared by the Dreamcast AICA ALSA driver.

## Important APIs and Data Structures
- MMIO constants include `G2_FIFO`, `SPU_MEMORY_BASE`, `ARM_RESET_REGISTER`, `SPU_REGISTER_BASE`, `AICA_CONTROL_POINT`, and `AICA_CONTROL_CHANNEL_SAMPLE_NUMBER`.
- Command constants include `AICA_CMD_KICK`, `AICA_CMD_START`, `AICA_CMD_STOP`, and `AICA_CMD_VOL`.
- Format constants `SM_8BIT`, `SM_16BIT`, and `SM_ADPCM` encode AICA channel sample modes.
- Buffer constants define `AICA_BUFFER_SIZE`, `AICA_PERIOD_SIZE`, `AICA_PERIOD_NUMBER`, channel offsets, DMA channel, and DMA mode.
- `struct aica_channel` is the firmware-visible channel-control block.
- `struct snd_card_aica` is the driver's ALSA card and playback runtime state.

## Control Flow
The header has no executable control flow. `aica.c` writes `struct aica_channel` instances to `AICA_CHANNEL0_CONTROL_OFFSET` and uses the constants to program sound RAM, issue commands, and run DMA.

## Dependencies
It expects kernel fixed-width integer types, timer/workqueue declarations, and ALSA pointer types through the including source file. It is specific to the Dreamcast AICA memory map.

## Integration Points
The structure layout is an ABI with the firmware loaded by `aica.c`; field order and size must match what the AICA ARM-side code expects. `SND_AICA_DRIVER` also binds the platform device and platform driver names.

## Risks
Incorrect addresses, buffer sizes, or structure layout changes can break playback or firmware communication. Because constants are absolute hardware addresses, they are not portable across other SuperH boards.

## Test and Build Signals
Compile success validates type availability through the include path. Runtime validation is AICA firmware accepting the channel descriptor, correct period sizing, and DMA writes landing at the expected sound RAM offsets.
