# Research: sources/linux/sound/pci/ctxfi/ctatc.h

## Purpose

`ctatc.h` defines the public Audio Transport Controller interface for the X-Fi driver. It describes ALSA device kinds, card/model metadata, per-stream PCM resource state, and the main `struct ct_atc` operation table and owned resources.

## Important APIs and Data Structures

- `enum CTALSADEVS` lists ALSA-facing devices: front, surround, CLFE, side, IEC958, mixer, and count.
- `struct ct_atc_chip_sub_details` and `struct ct_atc_chip_details` describe PCI chip and subsystem model metadata.
- `struct ct_atc_pcm` stores a substream, interrupt callback, timer instance, started bit, VM mapping, SRC/SRCIMP/AMIXER/SUM resources, and resource counts.
- `struct ct_atc` stores PCI/card identity, sample-rate state, model names, VM manager, mutex, PCM operations, routing/control operations, resource managers, mixer, hardware object, DAIOs, internal PCM SUMs, ADC SRCs/SRCIMPs, timer, and optional PM callbacks/state.
- Exported constructors are `ct_atc_create()` and `ct_atc_create_alsa_devs()`.

## Control Flow

This header provides the function-pointer surface. `ctatc.c` fills a preset `struct ct_atc` with concrete operations. ALSA PCM and mixer layers call those operations to prepare/start/stop streams, query positions, switch inputs, mute/unmute outputs, set S/PDIF status, and handle PM.

## Dependencies

The header depends on Linux types, mutex, PCI, timer, ALSA core, and local CT headers `ctvmem.h`, `cthardware.h`, and `ctresource.h`.

## Integration Points

`xfi.o`, `ctpcm.o`, `ctmixer.o`, `cttimer.o`, and the resource managers use `struct ct_atc` as the shared owner object. `cthardware.h` supplies the lower-level hardware method table embedded inside ATC.

## Risks

The large function-pointer table is powerful but easy to leave partially initialized if `ctatc.c` and the header diverge. `struct ct_atc_pcm` uses `void *` arrays for typed resources, so casts must remain consistent. PM-only fields are present only under `CONFIG_PM_SLEEP`, so source users need matching guards.

## Test and Build Signals

Build signals are clean inclusion across ATC, PCM, mixer, timer, and hardware files. Runtime signals are successful ATC creation, ALSA device creation, working PCM callbacks through the operation table, and no null callback dereferences in optional controls or PM paths.
