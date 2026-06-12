# Research: sources/linux/drivers/input/misc/sparcspkr.c

## Purpose
SPARC speaker beeper driver for BBC and Grover PC-speaker-like hardware. It exposes `SND_BELL` and `SND_TONE` input sound events.

## Important APIs/Data Structures
`struct sparcspkr_state` contains the speaker name, event callback, lock, input device, and BBC/Grover register data. `struct bbc_beep_info` stores clock frequency and mapped registers; `struct grover_beep_info` stores frequency and enable register mappings.

## Control Flow
Module init registers two platform drivers. Each probe maps the relevant OF resources, initializes state, and calls common `sparcspkr_probe()` to register an input sound device. Event callbacks validate `EV_SND`, map bell to 1000 Hz, convert frequency to a PIT-style count, and write hardware registers under a spinlock. Remove/shutdown stop the speaker and unmap resources.

## Dependencies
Depends on SPARC OF platform devices compatible with `SUNW,bbc-beep` or `SUNW,smbus-beep`, OF ioremap helpers, SBUS byte accessors, and input core.

## Integration Points
Userspace can drive beeps through the input sound interface. OF resources provide hardware register addresses; the BBC path also reads root `clock-frequency`.

## Risks
Frequency conversion clamps based on clock rate and may not match all hardware variants. Direct register writes require correct resource ordering. Error returns from event callbacks use `-1` rather than standard errno values.

## Test/Build Signals
Build is SPARC/platform/input dependent. Runtime checks are OF match/probe, audible bell/tone output, zero-value silence on shutdown/remove, and no register access faults.
