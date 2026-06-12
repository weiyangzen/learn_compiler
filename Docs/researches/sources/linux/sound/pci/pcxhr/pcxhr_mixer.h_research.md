# Research: sources/linux/sound/pci/pcxhr/pcxhr_mixer.h

## Purpose

This header exposes the PCXHR mixer creation entry point to the firmware/device setup path.

## Important APIs/Data Structures

- The sole exported API is `pcxhr_create_mixer(struct pcxhr_mgr *mgr)`, implemented by `pcxhr_mixer.c`.

## Control Flow

The header has no executable flow. It lets the firmware loader call mixer creation after the DSP is loaded, pipes are configured, and PCM devices have been created.

## Dependencies

It expects `struct pcxhr_mgr` to be declared by the including context, normally through `pcxhr.h`. It has only an include guard and no direct includes.

## Integration Points

`pcxhr_hwdep.c` includes this header and calls `pcxhr_create_mixer()` once for the manager after main firmware initialization. `pcxhr_core.c` includes it as part of the shared PCXHR implementation context, though the main exported relationship is from hwdep setup to mixer creation.

## Risks

The header is small, so the primary risk is signature drift between declaration and definition. Moving mixer creation earlier than firmware setup would be unsafe because mixer callbacks rely on working DSP/RMH transport and board capability flags.

## Test/Build Signals

A successful PCXHR build validates the declaration. Runtime evidence is the presence of ALSA mixer controls after firmware loading completes.
