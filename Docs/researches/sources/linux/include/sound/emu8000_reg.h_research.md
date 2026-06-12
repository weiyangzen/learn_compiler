# Research: sources/linux/include/sound/emu8000_reg.h

## Purpose
This header defines EMU8000 register access macros. It maps logical voice/global register names to the EMU8000 data ports and command format used by low-level read/write functions.

## Important APIs/Data Structures
Port macros `EMU8000_DATA0()`, `DATA1()`, `DATA2()`, `DATA3()`, and `PTR()` derive I/O addresses from `struct snd_emu8000`. `EMU8000_CMD(reg, chan)` composes register/channel commands. The numerous `*_READ` and `*_WRITE` macros call `snd_emu8000_peek()`, `snd_emu8000_peek_dw()`, `snd_emu8000_poke()`, or `snd_emu8000_poke_dw()` for per-voice registers such as CPF, PTRX, CVCF, VTFT, PSST, CSL, CCCA, envelope/LFO/filter registers, and global memory/register controls such as SMAL/SMAR/SMLD/SMRD and HWCF.

## Control Flow
There is no standalone flow, but macro expansion creates direct read/write calls. Drivers select a register/channel, compose the command, then perform 16-bit or 32-bit I/O through the EMU8000 helper functions.

## Dependencies
The header depends on `struct snd_emu8000` fields `port1`, `port2`, and `port3`, and on the exported low-level peek/poke functions from `emu8000.h`. It assumes callers serialize access appropriately, usually with the driver's register lock.

## Integration Points
EMU8000 voice programming, sample memory access, initialization, effect setup, and synth playback code include this header to program hardware registers by name rather than hand-coded port commands.

## Risks
These macros evaluate arguments in function-call contexts and perform hardware I/O; using the wrong width or channel writes the wrong register. `EMU8000_HWCF7_WRITE` is explicitly undocumented, so callers must treat it as hardware-sensitive.

## Test/Build Signals
Build signal is successful expansion in EMU8000 implementation files. Runtime signals include stable register readbacks, successful voice parameter programming, sample memory DMA/read/write behavior, and no lockups or stuck voices during synth playback.
