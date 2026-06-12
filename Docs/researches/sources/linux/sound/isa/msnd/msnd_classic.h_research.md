# Research: sources/linux/sound/isa/msnd/msnd_classic.h

## Purpose
`msnd_classic.h` defines the Classic/Monterey/Tahiti-specific hardware constants for the shared MSND implementation. It supplies Classic DSP I/O size, extra host-port registers, reset/memory selector values, MIDI routing constants, SMA offsets, queue sizes, firmware names, and the user-facing long name.

## Important APIs/Data Structures
The file is macro-only. Important groups include Classic HP registers (`HP_MEMM`, `HP_WAIT`, `HP_DSPR`, `HP_PROR`, `HP_BLKS`), memory/IRQ selector values, Classic DSP event IDs, queue constants (`DAR_BUFF_SIZE`, `MIDQ_BUFF_SIZE`, `DSPQ_BUFF_SIZE`, `DSPQ_DATA_BUFF`), MIDI input/output patch bits, and the Classic `SMA_*` shared-memory layout ending at `SMA__size`.

## Control Flow
No runtime logic is present, but `msnd_pinnacle.c` uses these definitions when `MSND_CLASSIC` is defined. The Classic path writes wait-state and bit-mode registers, resets the Proteus component, chooses the Classic memory and IRQ IDs, and validates Classic-specific I/O bases.

## Dependencies
It depends on the common definitions in `msnd.h` for generic queue and command constants. It also names firmware blobs under `turtlebeach/` that must be available to Linux firmware loading.

## Integration Points
`msnd_classic.c` selects this header by defining `MSND_CLASSIC` before including the shared board driver. The constants feed `snd_msnd_probe()`, `snd_msnd_initialize()`, Classic ISA resource mapping, and mixer/shared-memory writes.

## Risks
All offsets and selector values are hardware ABI. If the shared implementation assumes Pinnacle-only SMA fields in a Classic path, the offsets here may not map to the expected DSP variables. The comments in the wrapper indicate Classic support was not actively validated in ALSA.

## Test/Build Signals
Build signals come from compiling `msnd_classic.c` successfully. Runtime signals include acceptance of Classic I/O/memory/IRQ parameters, firmware load of `msndinit.bin` and `msndperm.bin`, DSP reset completion, and successful PCM/mixer registration.
