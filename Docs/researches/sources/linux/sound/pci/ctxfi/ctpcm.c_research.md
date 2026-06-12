# Research: sources/linux/sound/pci/ctxfi/ctpcm.c

## Purpose
This file exposes ctxfi PCM devices to ALSA. It defines playback, S/PDIF passthrough, and capture capabilities, maps ALSA PCM operations to ATC methods, and attaches timer instances for period notification.

## Important APIs and Data Structures
The key hardware descriptors are `ct_pcm_playback_hw`, `ct_spdif_passthru_playback_hw`, and `ct_pcm_capture_hw`. Runtime private data is `struct ct_atc_pcm`, allocated in open callbacks and freed through `ct_atc_pcm_free_substream()`. The public API is `ct_alsa_pcm_create()`.

## Control Flow
Open allocates `ct_atc_pcm`, selects the right hardware descriptor, applies ALSA constraints, and creates a timer instance. Prepare delegates to `atc->pcm_playback_prepare()`, `atc->spdif_passthru_playback_prepare()`, or `atc->pcm_capture_prepare()`. Trigger delegates start/stop to ATC PCM operations. Pointer callbacks ask ATC for byte position and convert to frames. `ct_alsa_pcm_create()` creates the ALSA PCM, assigns playback/capture ops, configures SG buffers, and installs channel maps.

## Dependencies
The file depends on `ctpcm.h`, `cttimer.h`, ALSA PCM APIs, and many function pointers in `struct ct_atc`. It uses the ATC PCI device for managed SG buffer allocation.

## Integration Points
`xfi.c` creates the card and ATC, then ATC device creation calls this file to register PCM devices. The timer layer calls back into `ct_atc_pcm_interrupt()` to report elapsed periods. S/PDIF passthrough interacts with ATC digital output mode.

## Risks
Unsupported trigger commands fall through as success in playback and stop capture by default, which may hide caller mistakes. Runtime private data lifetime depends on ALSA `private_free`. Pointer wrap logic resets out-of-range positions to zero. Timer allocation failure aborts open, so cleanup must remain correct.

## Test and Build Signals
Build signals are successful ALSA PCM compilation. Runtime signals include PCM device creation, mmap/SG buffer operation, correct period interrupts, valid channel maps, working S/PDIF passthrough, and no leaks after open/close/hw_free cycles.
