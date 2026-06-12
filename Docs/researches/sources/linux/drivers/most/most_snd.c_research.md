# Research: sources/linux/drivers/most/most_snd.c

## Purpose

`most_snd.c` is the ALSA sound component for the MOST core. It exposes MOST synchronous channels as ALSA PCM playback or capture devices, translates channel configuration strings into PCM hardware constraints, copies audio samples between ALSA runtime buffers and MOST buffer objects, and registers itself as a `most_component` named `sound`.

The driver is scoped to `MOST_CH_SYNC` channels. Playback uses a kernel thread to pull empty MBOs from mostcore, fill them from the ALSA ring buffer, and submit them back. Capture is completion-driven: received MBOs are copied into the ALSA ring buffer when mostcore calls the component completion callback.

## Important APIs and Data Structures

- `struct channel` is the per-MOST-channel ALSA state. It stores the ALSA substream, computed `snd_pcm_hardware`, `most_interface`, `most_channel_config`, channel id, period/buffer positions, playback task, wait queue, and the selected byte-order copy function.
- `struct sound_adapter` groups channels belonging to one `most_interface` under one ALSA card. It owns the channel list, `snd_card`, registration state, and PCM device index.
- `adpt_list` is the global list of active adapters.
- `sinfo[]` maps user-facing sample resolution strings (`8`, `16`, `24`, `32`) to bytes per sample and ALSA format bitmasks.
- `pcm_ops` wires ALSA callbacks to `pcm_open`, `pcm_close`, `pcm_prepare`, `pcm_trigger`, and `pcm_pointer`.
- `comp` is the `most_component` exported to mostcore. Its callbacks are `audio_probe_channel`, `audio_disconnect_channel`, `audio_rx_completion`, `audio_tx_completion`, and `audio_create_sound_card`.
- Copy helpers include raw memcpy plus byte-swapping variants for 16-, 24-, and 32-bit audio. The selected direction-specific wrapper is stored in `channel->copy_fn`.

## Control Flow

Initialization creates `adpt_list`, registers the MOST component, then registers the component's configfs subsystem. Exit deregisters configfs first and then the component.

Channel setup starts in `audio_probe_channel()`. The function rejects non-synchronous MOST channels, parses the config argument string of the form `<channels>x<sample-resolution>`, finds or creates an adapter for the interface, allocates a `struct channel`, computes the ALSA hardware parameters, creates an ALSA PCM device, assigns `pcm_ops`, and installs a managed vmalloc PCM buffer. `audio_create_sound_card()` registers the first adapter whose card is not yet registered after configuration completes.

`audio_set_hw_params()` enforces a fixed 48 kHz stream, period size equal to the MOST `buffer_size`, maximum buffer equal to `num_buffers * buffer_size`, fixed channel count, and a format mask derived from the sample width. It also verifies that `cfg->subbuffer_size` equals `channels * bytes_per_sample`.

On ALSA open, `pcm_open()` stores the substream, starts the playback thread for TX channels, starts the MOST channel, and copies the precomputed hardware constraints into `runtime->hw`. `pcm_close()` stops the playback thread for TX and stops the MOST channel. `pcm_prepare()` selects the copy routine according to stream direction, sample endianness, and physical width, then resets ring-buffer counters. `pcm_trigger()` toggles `is_stream_running` and wakes the playback wait queue on start. `pcm_pointer()` returns the current frame position.

`copy_data()` is the central data mover. It calculates frame count from MBO length and `cfg->subbuffer_size`, copies one or two spans to handle ALSA ring-buffer wraparound, advances `buffer_pos`, accumulates `period_pos`, and returns whether an ALSA period elapsed.

Playback is handled by `playback_thread()`: it waits until the stream is running and `most_get_mbo()` returns a buffer. It copies PCM data when running, clears the MBO when stopped, submits the MBO with `most_submit_mbo()`, and notifies ALSA when a period completed. Capture is handled by `audio_rx_completion()`, which looks up the channel, copies data into ALSA if running, returns the MBO to mostcore with `most_put_mbo()`, and emits period notifications. `audio_tx_completion()` wakes the playback thread so it can request and fill another MBO.

Disconnect removes the channel from its adapter and frees the adapter and ALSA card when the adapter has no remaining channels.

## Dependencies

This file depends on Linux ALSA core and PCM APIs, kernel threads, wait queues, list handling, allocation helpers, and the MOST core API in `<linux/most.h>`. It calls mostcore entry points such as `most_register_component()`, `most_register_configfs_subsys()`, `most_start_channel()`, `most_stop_channel()`, `most_get_mbo()`, `most_submit_mbo()`, and `most_put_mbo()`.

The audio format logic depends on ALSA format helpers such as `snd_pcm_format_physical_width()` and `snd_pcm_format_big_endian()`. The buffer model assumes `runtime->dma_area` is a linear vmalloc-backed ALSA PCM area managed by `snd_pcm_set_managed_buffer_all()`.

## Integration Points

- mostcore calls `audio_probe_channel()` while binding a MOST channel to the sound component.
- mostcore calls `audio_create_sound_card()` after component configuration is complete.
- mostcore calls `audio_rx_completion()` and `audio_tx_completion()` from channel transfer completion paths.
- ALSA userspace opens the created PCM devices and drives the standard prepare/trigger/pointer lifecycle.
- Configfs integration comes from `most_register_configfs_subsys(&comp)`, so the component is configurable through the MOST component infrastructure.

## Risks

- There is little explicit locking around `is_stream_running`, `buffer_pos`, `period_pos`, `substream`, and adapter/channel lists. The code relies on ALSA and mostcore sequencing; races during trigger, completion, and disconnect would be high-impact.
- `arg_list` is copied with `strscpy()` but the return value is ignored. Overlong configuration strings can be truncated before parsing.
- The driver supports only fixed 48 kHz synchronous streams. Misconfigured channel metadata returns `-EINVAL`, but there is no fallback negotiation.
- 24-bit byte swapping walks in 3-byte groups and silently returns for buffers smaller than 2 bytes; unusual buffer sizes could expose format assumptions.
- `audio_probe_channel()` may call `release_adapter()` on errors after appending a partially initialized channel, so error-path ownership is subtle.
- `copy_data()` assumes the MOST `subbuffer_size` maps exactly to ALSA frame bytes, which is validated at setup but would break if the channel configuration is mutated later.

## Test and Build Signals

- Build coverage requires `CONFIG_MOST` plus ALSA sound support and the MOST component APIs.
- Runtime smoke tests need a MOST synchronous TX or RX channel bound to `sound`, with config strings such as `2x16`.
- Expected kernel log signals include errors for incompatible channel type, bad PCM format, unsupported PCM format, bad channel count, and subbuffer-size mismatch.
- ALSA-facing tests should verify PCM open/prepare/start/stop, correct period notification cadence, endian conversion for 16/24/32-bit formats, and disconnect while streams are stopped.
