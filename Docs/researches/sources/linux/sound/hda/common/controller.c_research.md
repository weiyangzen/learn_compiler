# Research: sources/linux/sound/hda/common/controller.c

## Purpose
`controller.c` implements the common HD-audio controller side for ALSA. It binds ALSA PCM operations to `hdac_stream` objects, handles stream position/timestamp reporting, provides command transport callbacks for the codec layer, services interrupts, probes/configures codecs, and initializes/frees controller streams.

## Important APIs/data structures
- `struct azx`, `struct azx_dev`, and `struct azx_pcm` are declared in `hda_controller.h`; this file operates on them through helpers such as `azx_stream()`, `stream_to_azx_dev()`, and `get_azx_dev()`.
- PCM ops are implemented by `azx_pcm_open()`, `azx_pcm_close()`, `azx_pcm_hw_params()`, `azx_pcm_hw_free()`, `azx_pcm_prepare()`, `azx_pcm_trigger()`, `azx_pcm_pointer()`, and `azx_get_time_info()`.
- Public position helpers include `azx_get_pos_lpib()`, `azx_get_pos_posbuf()`, and `azx_get_position()`.
- Bus command callbacks are `azx_send_cmd()` and `azx_get_response()` via `bus_core_ops`.
- Codec/controller lifecycle exports include `azx_bus_init()`, `azx_probe_codecs()`, `azx_codec_configure()`, `azx_init_streams()`, `azx_free_streams()`, `azx_init_chip()`, `azx_stop_chip()`, `azx_stop_all_streams()`, and `azx_interrupt()`.
- Optional DSP loader hooks are compiled under `CONFIG_SND_HDA_DSP_LOADER`.

## Control flow
PCM open takes a codec PCM reference, serializes with `chip->open_mutex`, assigns an `hdac_stream`, initializes runtime hardware constraints from `hda_pcm_stream`, powers up the codec, and calls the codec stream open callback. Prepare resets and configures the stream format, sets up the DMA engine, applies stream tag workarounds, and delegates converter setup to `snd_hda_codec_prepare()`.

Trigger handling validates prepared/unlocked state, computes the stream-sync bit mask for the PCM group, sets SSYNC, starts or stops each stream under `bus->reg_lock`, calls `snd_hdac_stream_sync()`, clears SSYNC, and initializes stream timecounters. Pointer and timestamp callbacks read controller position, include controller/codec delay, and optionally provide link or link-synchronized timestamps on x86 GTS-capable hardware.

Command transport normally uses CORB/RIRB through `snd_hdac_bus_send_cmd()` and `snd_hdac_bus_get_response()`. On response failure, `azx_rirb_get_response()` escalates through polling mode, MSI disable/reset, probe failure handling, bus reset retry, and finally single immediate-command mode if enabled.

Codec probing first sends a vendor-ID parameter verb to each advertised slot under the command mutex. Failed slots are removed from `codec_mask` and the controller is reset. Successful slots create `hda_codec` instances, copy jack/beep/control options, then `azx_codec_configure()` asks each codec to configure and unregisters failed ones when at least one codec succeeds.

## Dependencies
The file depends on Linux interrupt, runtime PM, delay, clocksource, and x86 TSC support. ALSA dependencies include core, PCM params, HDA register/core helpers, and codec helpers from `hda_local.h`. It includes `controller_trace.h` with `CREATE_TRACE_POINTS`, making this file the tracepoint definition unit.

## Integration points
- Codec-layer integration is through `snd_hda_attach_pcm_stream()`, `snd_hda_codec_prepare()`, `snd_hda_codec_cleanup()`, `snd_hda_codec_new()`, `snd_hda_codec_configure()`, and `snd_hda_bus_reset_codecs()`.
- Low-level `hdac_bus` callbacks connect controller command transport to codec verb execution.
- IRQ handling integrates with `snd_hdac_bus_handle_stream_irq()`, `snd_pcm_period_elapsed()`, and RIRB update routines.
- Runtime PM avoids servicing interrupts when the card device is inactive for PM-runtime-capable chips.
- Tracepoints expose PCM open/close/hw_params/prepare/trigger and position events.

## Risks
- Response fallback is complex and hardware-sensitive. Polling fallback, MSI disabling, bus reset, and single-command mode each have different failure behavior and can mask or expose codec communication bugs.
- `azx_pcm_open()` traces `azx_dev` immediately after assignment; if assignment fails, tracepoint users must tolerate a null stream pointer only if the tracepoint path does.
- Stream trigger groups depend on consistent card membership and valid `runtime->private_data`; mismatched grouped substreams can corrupt the sync bit mask.
- Timestamp code under `CONFIG_X86` avoids wall-clock rollover windows with bounded retries; rate or counter assumptions can affect audio timestamp correctness.
- DSP loader support temporarily overwrites stream state for a playback stream; cleanup must restore saved state when the stream was already opened.
- Codec probing accesses possibly nonexistent codec slots; the reset-after-failure path is necessary and risky for controller state.

## Test/build signals
- Build variants should cover normal CORB/RIRB, `AZX_DCAPS_PIO_COMMANDS`, `CONFIG_SND_HDA_DSP_LOADER`, x86/non-x86 timestamp paths, and runtime PM.
- Runtime checks include PCM open/prepare/trigger/close, period interrupts, position monotonicity, no unexpected fallback to polling/single-cmd, codec probe logs, and successful suspend/resume.
- Trace validation can use `hda_controller` tracepoints for stream lifecycle and position events.
