# Research: sources/linux/sound/isa/msnd/msnd.h

## Purpose
`msnd.h` is the shared hardware contract for Turtle Beach MultiSound drivers. It defines DSP memory layout, host-port registers, queue formats, command values, status bits, helper conversion macros, the central `struct snd_msnd`, and the shared function prototypes.

## Important APIs/Data Structures
The key data structure is `struct snd_msnd`, which combines ALSA objects (`snd_card`, raw MIDI, PCM substreams), hardware resources (`io`, `irq`, `base`, `mappedbase`), shared-memory queue pointers (`SMA`, `DAPQ`, `DARQ`, `MODQ`, `MIDQ`, `DSPQ`), type selection (`msndClassic` or `msndPinnacle`), state flags, mixer level arrays, calibration settings, PCM format/rate/channel state, and DMA position bookkeeping. The header also defines queue field offsets such as `JQS_wHead`, `DAQDS_wStart`, and DSP command IDs such as `HDEX_PLAY_START`, `HDEX_RECORD_STOP`, and `HDEX_AUX_REQ`.

## Control Flow
The header does not execute logic, but its constants drive the control flow in the implementation files. Board code maps SRAM, assigns `SMA` and queue pointers from the offsets here, initializes queues using `snd_msnd_init_queue()`, sends commands with `snd_msnd_send_dsp_cmd()` and `snd_msnd_send_word()`, and exports PCM/mixer devices through `snd_msnd_pcm()` and `snd_msndmix_new()`.

## Dependencies
It includes `<sound/pcm.h>` for PCM substream and format types and assumes Linux I/O memory accessors in implementation files. It is paired with `msnd_classic.h` or `msnd_pinnacle.h`, which define card-specific constants such as `DSP_NUMIO`, `DSPQ_DATA_BUFF`, `SMA_*`, and firmware file names.

## Integration Points
`msnd.c`, `msnd_pinnacle.c`, and `msnd_pinnacle_mixer.c` all include this header. The exported prototypes are the boundary between common DSP/PCM code, board attach/probe code, and mixer code.

## Risks
Most constants are fixed hardware ABI values; incorrect offsets corrupt the DSP shared-memory area. Several flags are bit positions in a shared `unsigned long`, so adding or reordering them would affect all call sites. The `struct snd_msnd` mixes common and board-specific state, which makes Classic and Pinnacle differences dependent on `type` and per-board headers.

## Test/Build Signals
Successful build requires all implementation files to agree on these constants and function prototypes. Runtime signals are indirect: card detection, queue initialization, PCM registration, and mixer creation must all work with the offsets and fields declared here.
