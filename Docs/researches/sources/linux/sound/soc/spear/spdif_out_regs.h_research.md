# Research: sources/linux/sound/soc/spear/spdif_out_regs.h

## Purpose
This header defines SPEAr SPDIF output register offsets and bit masks.

## Important APIs/Data Structures
Offsets include soft reset, FIFO data, interrupt status/clear/enable, control, status, channel-status/user/validity registers, pause/latency, frame length, and config registers. Masks define reset, interrupt causes, output opmodes, normal state, divider fields, sample-read fields, memory format, parity/user/valid/channel-status source selection, and FIFO DMA trigger levels.

## Control Flow
There is no executable logic. `spdif_out.c` uses these constants to reset hardware, configure DMA FIFO format, clear/mask interrupts, program clock divider, and choose output mode.

## Dependencies
It has no external dependencies besides inclusion by the driver.

## Integration Points
This header is specific to the SPEAr SPDIF output driver.

## Risks
The definitions are hardware contract values. Any incorrect mask or shift will cause silent register misprogramming, especially divider and opmode fields.

## Test/Build Signals
Compile signal is inclusion by `spdif_out.c`. Runtime signal is correct SPDIF playback at multiple rates and mute/off mode transitions.
