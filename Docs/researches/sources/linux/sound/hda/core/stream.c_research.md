# Research: sources/linux/sound/hda/core/stream.c

## Purpose
`stream.c` implements HD-audio stream lifecycle management: stream allocation, register setup, DMA buffer descriptor programming, start/stop/reset, synchronization, timecounter support, SPIB/DRSM helpers, and optional DSP firmware-loading streams.

## Important APIs/Data Structures
The file exports many `snd_hdac_stream_*` helpers plus `snd_hdac_get_stream_stripe_ctl()`, `snd_hdac_get_stream()`, `snd_hdac_stop_streams()`, and optional `snd_hdac_dsp_*` routines. The key data structures are `struct hdac_bus`, `struct hdac_stream`, ALSA PCM/compress runtime objects, DMA buffers, BDL entries, `cyclecounter`, and `timecounter`.

## Control Flow
Streams are initialized onto the bus list, assigned to PCM/compress users, reset, configured with buffer sizes and stream format, then started by enabling interrupts, stripe control, and DMA run bits. Stop and cleanup clear run state, interrupts, and BDL registers. BDL setup splits periods into hardware entries, handles 4K alignment quirks, and optionally adds position adjustment. Sync helpers coordinate multiple streams through SSYNC and status polling.

## Dependencies
The implementation depends on ALSA PCM/compress APIs, HDA register accessors, DMA SG helpers, kernel polling/delay APIs, clocksource math, and tracepoints from `trace.h`.

## Integration Points
HDA controller and codec drivers call these helpers during PCM open/hw_params/prepare/trigger/close paths. SOF and other DSP loaders use the optional firmware-loading path under `CONFIG_SND_HDA_DSP_LOADER`. SPIB and DRSM helpers integrate with extended HDA capabilities.

## Risks
Correctness depends on register ordering, bus quirks (`access_sdnctl_in_dword`, `align_bdle_4k`, `bdl_pos_adj`, `snoop`, `addr_offset`), and locking around stream assignment. BDL overflow returns `-EINVAL`. Rate mismatch between runtime and hardware timing affects delay and sync behavior. Timeout paths can reset streams if RUN does not clear.

## Test/Build Signals
Build coverage comes from HDA controller drivers. Runtime signals include working PCM playback/capture, no BDL overflow debug messages, tracepoints for start/stop, correct period interrupts, stable suspend/resume, and DSP firmware load success when enabled.
