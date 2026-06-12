# Research: sources/linux/sound/drivers/vx/vx_pcm.c

## Purpose

`vx_pcm.c` implements common ALSA PCM playback and capture support for Digigram VX cards. It allocates DSP pipes, configures stream formats and clocks, starts/stops pipes and streams, moves audio data through pseudo-DMA register transfers, tracks PCM positions, and handles DSP buffer interrupts.

## Important APIs and Data Structures

- Public entry points are `vx_pcm_update_intr(struct vx_core *chip, unsigned int events)` and `snd_vx_pcm_new(struct vx_core *chip)`.
- `struct vx_pipe` instances represent DSP playback or capture pipes, including pipe number, direction, channel count, data mode, buffer pointers, period accounting, running/prepared state, substream, and optional monitoring pipe.
- Hardware descriptions are in `vx_pcm_playback_hw` and `vx_pcm_capture_hw`.
- DSP helpers allocate/free pipes, set stream formats, query h-buffer size, toggle pipe state, start/stop streams, update sample counts, and send end-of-buffer notifications.
- ALSA PCM ops include open, close, prepare, trigger, and pointer callbacks for playback and capture.

## Control Flow

`snd_vx_pcm_new()` first calls `vx_init_audio_io()`, which queries supported input/output counts via `CMD_SUPPORTED`, allocates pipe pointer arrays, queries and sets the IBL size, and stores audio capability information. It then creates one ALSA PCM device per codec with playback and/or capture streams and vmalloc-backed buffers.

Playback open allocates or reuses a stereo playback pipe for the PCM device, increments its reference count, installs hardware constraints, and stores the pipe in runtime private data. Capture open allocates a capture pipe and may allocate a playback monitoring pipe if monitoring is active. Close paths release pipes and monitoring references.

Prepare sets or reopens playback data mode if IEC958 non-audio status changed, enforces a single active sample rate while PCM is running, sets the VX clock, programs the DSP stream format, chooses transfer alignment, initializes buffer/period accounting, and marks the pipe prepared.

Trigger start preloads two playback chunks, starts the DSP stream, toggles the pipe to running through `CMD_CONF_PIPE` plus IRQA, increments `pcm_running`, and marks the pipe running. Stop pauses/stops the pipe and stream and decrements `pcm_running`; pause and release only toggle the pipe.

Interrupt processing reads async/end-of-buffer event details, updates playback positions, transfers requested playback chunks, and scans capture pipes on every interrupt to move available h-buffer bytes into ALSA buffers and signal period elapsed when enough bytes accumulate.

## Dependencies

This file depends on ALSA PCM APIs, VX core message/RIH helpers, VX command definitions, VX hardware pseudo-DMA callbacks/macros, UER clock control through `vx_set_clock()`, and mixer monitoring through `vx_set_monitor_level()`.

## Integration Points

Firmware setup calls `snd_vx_pcm_new()` after DSP firmware is loaded. VX IRQ handling calls `vx_pcm_update_intr()` from the threaded IRQ handler. Mixer code and PCM code share monitoring, audio gain, clock, IEC958 data-mode, and `pcm_running` state. Hardware-specific VX drivers provide the low-level pseudo-DMA and register operations used for actual sample transfer.

## Risks

Pipe and stream state is tightly coupled to DSP command sequencing; failures during start can leave a stream stopped but a pipe partially configured. Playback h-buffer queries switch the DSP host interface to stream mode and must be followed by disconnect RIH commands. Capture transfer keeps a final six bytes for alignment and mixes byte-wise and pseudo-DMA reads, so alignment bugs can corrupt samples. The code forbids changing sample rate while any PCM stream is running. Monitoring pipe reference handling must stay balanced across capture open/close.

## Test and Build Signals

Build signals include successful compilation with ALSA PCM and VX command/core definitions. Runtime validation should cover PCM device creation per codec, supported input/output counts, IBL query and period minimum update, playback and capture at 16-bit and 24-bit formats, start/stop/pause triggers, period elapsed callbacks, pointer monotonicity and wraparound, XRUN behavior on h-buffer errors, capture monitoring, IEC958 data-mode pipe reopen, and interrupt-driven playback chunk refill.
