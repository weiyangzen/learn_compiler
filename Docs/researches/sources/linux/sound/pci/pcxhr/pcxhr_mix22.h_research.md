# Research: sources/linux/sound/pci/pcxhr/pcxhr_mix22.h

## Purpose

This header exposes the HR222/MIX22 stereo-card helper interface and level range constants to the generic PCXHR driver code.

## Important APIs/Data Structures

- Setup and clock prototypes: `hr222_sub_init()`, `hr222_sub_set_clock()`, and `hr222_get_external_clock()`.
- Utility prototypes: `hr222_read_gpio()`, `hr222_write_gpo()`, and `hr222_manage_timecode()`.
- Level constants define HR222 playback, line-capture, and microphone capture min/zero/max mixer codes.
- Mixer/hardware prototypes expose analog level updates, capture source routing, IEC958 capture/update byte handling, and optional mic control creation.

## Control Flow

The header has no executable flow. It allows generic PCXHR code to branch on `mgr->is_hr_stereo` and call HR222-specific implementations for clocking, mixer programming, GPIO, LTC, and IEC958 behavior.

## Dependencies

It forward-declares `struct pcxhr_mgr` but relies on callers having definitions for `enum pcxhr_clock_type` and `struct snd_pcxhr`, usually from `pcxhr.h`.

## Integration Points

`pcxhr.c`, `pcxhr_hwdep.c`, and `pcxhr_mixer.c` include this header to dispatch stereo-card behavior to `pcxhr_mix22.c`. The constants are also used to present correct ALSA mixer ranges for HR222 cards.

## Risks

Prototype or range mismatches would break the generic-to-HR222 dispatch path. The comment typo in the file header is harmless, but the min/zero/max constants are semantic hardware contracts and should not be changed without checking `pcxhr_mix22.c` conversion logic and ALSA TLV scales.

## Test/Build Signals

Successful builds confirm the declared helper signatures match their definitions. Runtime evidence includes HR222-specific mixer ranges, mic controls only on supported boards, and no unresolved references from generic PCXHR paths.
