# Research: sources/linux/sound/firewire/bebob/bebob_proc.c

## Purpose
This file creates BeBoB ALSA procfs diagnostics for hardware information, stream formations, clock state, and optional meters.

## Important APIs/Data Structures
`struct hw_info` mirrors the BeBoB information register block. Proc readers format firmware identity, meter values from `snd_bebob_meter_spec`, formation tables, and clock/rate status. `snd_bebob_proc_init()` creates the `firewire` proc directory and child entries.

## Control Flow
Each proc read obtains the relevant data on demand: hardware info reads a BeBoB register block, meters call the model-specific meter callback, formation prints cached discovery results, and clock reads the current rate and clock source.

## Dependencies
The file depends on ALSA info/proc APIs, BeBoB register reads, model-specific rate/meter specs, and stream clock-source detection.

## Integration Points
Proc output reflects state populated by `bebob_stream_discover()` or special M-Audio discovery. It is diagnostic and does not control streaming.

## Risks
Hardware register reads can fail silently from the user's perspective because proc readers return partial or empty output. Meter sizes are derived from spec label counts, so bad model specs can cause rejected reads or misleading channel labels.

## Test/Build Signals
Runtime signals include `/proc/asound/card*/firewire/clock`, `firmware`, `formation`, and optional `meter` entries with plausible contents after card registration.
