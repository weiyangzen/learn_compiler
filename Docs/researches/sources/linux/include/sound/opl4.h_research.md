# Research: sources/linux/include/sound/opl4.h

## Purpose
This header declares the OPL4 driver creation API and links OPL4 support to the existing OPL3 FM-synthesis infrastructure.

## Important APIs/Data Structures
It forward-declares `struct snd_opl4` and declares `snd_opl4_create`, which takes a card, FM port, PCM port, sequencer device number, and returns both an `snd_opl3` and `snd_opl4` instance.

## Control Flow
A card driver calls `snd_opl4_create` during probe. The helper creates or exposes the OPL3-compatible FM side and the OPL4 PCM/wavetable side, using the provided ports and sequencer-device index.

## Dependencies
The header includes `sound/opl3.h`, inheriting OPL3 register, hwdep, timer, and sequencer dependencies.

## Integration Points
OPL4-capable Yamaha sound-card drivers use this as the creation entry point while reusing OPL3 facilities for FM synthesis and sequencer exposure.

## Risks
The function returns two coupled device objects, so callers must handle partial creation failures and teardown consistently. FM and PCM ports must match hardware decoding or the wrong register bank may be accessed.

## Test/Build Signals
Build signals are OPL4 driver users compiling. Runtime signals include successful OPL3/OPL4 creation, sequencer registration when requested, FM register access, and PCM/wavetable port operation.
