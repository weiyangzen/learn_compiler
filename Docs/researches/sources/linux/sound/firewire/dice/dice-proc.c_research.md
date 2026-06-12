# Research: sources/linux/sound/firewire/dice/dice-proc.c

## Purpose
This file creates ALSA procfs diagnostics for DICE register state and cached stream formations.

## Important APIs/Data Structures
`dice_proc_read_mem()` reads DICE private-space quadlets and converts endianness. `dice_proc_fixup_string()` repairs DICE byte-swapped strings. `dice_proc_read()` formats section, global, TX, RX, and extended-sync registers. `dice_proc_read_formation()` prints cached PCM/MIDI formations.

## Control Flow
Proc reads fetch current hardware register blocks, decode known fields, guard output by section sizes, and print human-readable state. `snd_dice_create_proc()` creates `/proc/asound/.../firewire/dice` and `formation`.

## Dependencies
The file depends on DICE interface register constants, raw FireWire transactions, ALSA info APIs, and cached format arrays in `struct snd_dice`.

## Integration Points
Diagnostics reflect transaction initialization, stream register programming, clock state, and detector output. It does not mutate hardware.

## Risks
Bad or changing section sizes can truncate output. DICE string byte order is unusual; missing fixup would produce unreadable names. Proc reads can fail silently if transactions fail.

## Test/Build Signals
Runtime signals include readable proc nodes with valid section offsets, clock/status fields, stream channel counts, names when available, and formation data matching PCM constraints.
