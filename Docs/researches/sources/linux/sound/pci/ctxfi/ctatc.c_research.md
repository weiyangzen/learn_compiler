# Research: sources/linux/sound/pci/ctxfi/ctatc.c

## Purpose

`ctatc.c` implements the X-Fi Audio Transport Controller resource-management object. It identifies card models, creates hardware and resource managers, builds internal routing topology, prepares/starts/stops PCM playback and capture, handles S/PDIF passthrough, exposes device-control operations, and supports suspend/resume.

## Important APIs and Data Structures

- `subsys_20k1_list`, `subsys_20k2_list`, and `ct_subsys_name[]` map PCI subsystem IDs to X-Fi models.
- `alsa_dev_funcs[]` creates ALSA PCM and mixer devices for front, surround, CLFE, side, IEC958, and mixer controls.
- `rsc_mgr_funcs[]` creates SRC, SRCIMP, AMIXER, SUM, and DAIO managers.
- `struct ct_atc_pcm` tracks one ALSA PCM stream's allocated SRC, SRCIMP, AMIXER, SUM, VM block, timer, and started state.
- PCM operation implementations include playback/capture prepare/start/stop/position and resource release.
- Control operations select analog/digital inputs, unmute DAIO outputs/inputs, manage S/PDIF channel status, passthrough, output switching, and model capabilities.
- `ct_atc_create()` is the exported constructor; `ct_atc_create_alsa_devs()` creates ALSA devices after ATC construction.

## Control Flow

ATC creation allocates and presets a `struct ct_atc`, identifies the card, creates the virtual memory manager, creates the chip-specific hardware object, initializes card hardware, creates all resource managers, creates the internal mixer, allocates DAIO/SRC/SRCIMP/SUM resources, connects the default topology, creates a timer, and registers an ALSA low-level device for cleanup.

Playback prepare releases old stream resources, allocates a MEMRD SRC and AMIXERs, maps the ALSA DMA buffer into device virtual memory, connects SRC output to internal PCM SUM nodes, and prepares a timer. Playback start sets SRC start/loop/current addresses, enables bus mastering, commits SRC state, and starts the timer. Capture prepare allocates DAIO-derived routing resources, optional conversion SRCs, SRCIMPs, AMIXERs, and SUMs, then connects internal mixer outputs to a MEMWR SRC. Capture start disables relevant SRCs, programs format/address state, enables SRCs synchronously, and starts the timer.

S/PDIF passthrough reinitializes the SPDIF DAO with passthrough settings, updates IEC958 status, may retune the PLL, allocates a passthrough MEMRD path, and connects it to SPDIF output.

## Dependencies

This file depends on CT resource managers (`ctsrc`, `ctamixer`, `ctdaio`, `ctresource`, `ctimap`), virtual memory (`ctvmem`), mixer (`ctmixer`), ALSA PCM/mixer helpers, timer support, and the hardware abstraction in `cthardware.h`. It also depends on PCI subsystem quirk lookup and ALSA power management under `CONFIG_PM_SLEEP`.

## Integration Points

The PCI-facing driver creates the ATC object, while ALSA PCM and mixer code call the function pointers stored in `struct ct_atc`. Hardware-specific operations are reached through `atc->hw`. Resource topology connects logical mixer ports to DAIO outputs, DAIO inputs to SRCs, and PCM streams to device virtual memory.

## Risks

Resource lifecycle is complex: partial failures must unwind all allocated SRC/SRCIMP/AMIXER/SUM/DAIO objects, VM mappings, and topology links. MSR and channel counts affect fixed-size arrays and conjugate walks. S/PDIF passthrough mutates PLL and DAO configuration and must restore normal routing on exit. The provided source snapshot contains duplicated lines and brace anomalies in several functions, which are direct compile-risk indicators for this subset.

## Test and Build Signals

Build signals are successful compilation with all CT resource modules and both hardware backends. Runtime signals include correct model identification logs, successful creation of ALSA PCM/mixer devices, playback/capture at multiple rates and channel counts, correct input source switching, working S/PDIF status/passthrough controls, balanced resource release on stream close, and suspend/resume restoring topology.
