# Research: sources/linux/sound/core/pcm_lib.c

## Purpose

`pcm_lib.c` implements the ALSA PCM core library helpers that sit between low-level PCM drivers and the user-facing native PCM layer. Its main responsibilities are hardware-pointer accounting, XRUN/drain state updates, playback silence filling, hardware-parameter interval refinement helpers, generic PCM ioctl helpers, blocking read/write transfer loops, DMA cache synchronization hooks, and channel-map control creation.

## Important APIs/Data Structures

- `snd_pcm_playback_silence()` maintains `runtime->silence_start` and `runtime->silence_filled` and fills playback gaps with format-correct silence through either driver `fill_silence` or `snd_pcm_format_set_silence()`.
- `__snd_pcm_xrun()`, `snd_pcm_update_state()`, and `snd_pcm_update_hw_ptr()` update runtime state from driver pointers, detect underrun/overrun thresholds, wake sleepers, and stop streams on XRUN or completed drain.
- `snd_interval_refine()`, `snd_interval_mul()`, `snd_interval_div()`, `snd_interval_muldivk()`, `snd_interval_mulkdiv()`, `snd_interval_ratnum()`, `snd_interval_list()`, and `snd_interval_ranges()` are the numeric constraint engine used by `pcm_native.c`.
- `snd_pcm_hw_rule_add()` and `snd_pcm_hw_constraint_*()` register runtime hardware-parameter rules and fixed constraints for masks, ranges, lists, rational rates, significant bits, steps, powers of two, and no-resample rates.
- `_snd_pcm_hw_params_any()`, `_snd_pcm_hw_param_setempty()`, `snd_pcm_hw_param_value()`, `snd_pcm_hw_param_first()`, and `snd_pcm_hw_param_last()` initialize, collapse, and query `struct snd_pcm_hw_params`.
- `snd_pcm_lib_ioctl()` handles driver-default internal ioctls for reset, channel info, FIFO size, and sync ID.
- `snd_pcm_period_elapsed_under_stream_lock()` and `snd_pcm_period_elapsed()` are the driver IRQ/process-context notifications for one or more elapsed periods.
- `__snd_pcm_lib_xfer()` is the shared blocking transfer loop behind user and kernel read/write helpers.
- `snd_pcm_add_chmap_ctls()`, `snd_pcm_std_chmaps`, and `snd_pcm_alt_chmaps` expose fixed channel-map controls.

Important runtime state includes `struct snd_pcm_runtime` fields such as `status->hw_ptr`, `control->appl_ptr`, `hw_ptr_base`, `hw_ptr_interrupt`, `boundary`, `buffer_size`, `period_size`, `avail_max`, `twake`, `sleep`, `tsleep`, `silence_*`, `audio_tstamp_config`, and `audio_tstamp_report`.

## Control Flow

Hardware progress starts when a driver calls `snd_pcm_period_elapsed()` or native ioctl/status paths call `snd_pcm_update_hw_ptr()`. The helper reads `ops->pointer()`, normalizes the position to `min_align`, handles ring-buffer wrap through `hw_ptr_base`, optionally corrects for missing period wakeups or debug jiffies checks, fills playback silence, updates timestamps, and finally calls `snd_pcm_update_state()`.

`snd_pcm_update_state()` computes available frames using `snd_pcm_avail()`, records `avail_max`, transitions draining playback to setup through `snd_pcm_drain_done()` when the buffer empties, triggers XRUN through `__snd_pcm_xrun()` when `stop_threshold` is reached, and wakes `sleep` or `tsleep` waiters when `avail_min` or `twake` is met.

The read/write loop in `__snd_pcm_lib_xfer()` validates access mode and stream state, chooses interleaved or noninterleaved copying, starts capture when needed, waits for availability unless nonblocking, unlocks around user/kernel copy, synchronizes DMA buffers for CPU/device access, advances `appl_ptr` with `pcm_lib_apply_appl_ptr()`, and starts playback once `start_threshold` is satisfied.

The hardware-constraint helpers are called from `pcm_native.c` during open and parameter refinement. Rules narrow masks or intervals until a fixed point, while list/range/rational helpers encode common driver constraints.

## Dependencies

This file depends on Linux kernel allocation, scheduling, wait queues, signals, math64 division, exports, and ALSA core headers. It calls driver callbacks in `struct snd_pcm_ops`: `pointer`, `get_time_info`, `trigger` through `snd_pcm_stop()`, `copy`, `fill_silence`, and `ack`. It uses `pcm_local.h` for internal declarations and availability helpers, `pcm_trace.h` when `CONFIG_SND_PCM_XRUN_DEBUG` is enabled, `snd_dma_buffer_sync()` for explicit DMA sync, and `snd_ctl_*` APIs for channel-map controls.

## Integration Points

- Low-level PCM drivers use `snd_pcm_set_ops()`, `snd_pcm_period_elapsed()`, constraint registration helpers, channel-map helpers, and generic `snd_pcm_lib_ioctl()`.
- `pcm_native.c` calls the interval/rule helpers for `SNDRV_PCM_IOCTL_HW_REFINE/HW_PARAMS`, calls `pcm_lib_apply_appl_ptr()` for mmap sync, rewind, and forward paths, and relies on `__snd_pcm_lib_xfer()` for read/write file operations.
- `pcm_memory.c` supplies the DMA buffer backing that transfer and silence helpers access through `runtime->dma_area`.
- `pcm_misc.c` supplies format width and silence patterns used by channel info, FIFO conversion, and silence filling.
- `pcm_timer.c` receives timer interrupts from `snd_pcm_period_elapsed_under_stream_lock()` when PCM timers are enabled.

## Risks

- Hardware pointer wrap and boundary math are central correctness risks; bad driver pointer values, missed interrupts, or non-period wakeup mode can misreport availability or create false XRUNs.
- `__snd_pcm_lib_xfer()` unlocks around copy operations, so buffer lifetime and `buffer_accessing` accounting must remain consistent with hw_params, mmap, and hw_free paths.
- `pcm_lib_apply_appl_ptr()` rolls back `appl_ptr` when driver `ack` fails; callers must treat `-EPIPE` as a state-changing XRUN path.
- Silence filling in free-running mode intentionally treats `silence_filled` as including valid user samples, which can be surprising for changes to `silence_size` semantics.
- Constraint helpers use saturating arithmetic around `UINT_MAX`; off-by-one behavior for open intervals and rational rates can reject valid hardware settings.
- Debug tracepoints are compiled only under configuration gates, so diagnostics available in one build may not exist in another.

## Test/Build Signals

Build coverage should include ALSA core with and without `CONFIG_SND_PCM_XRUN_DEBUG`, `CONFIG_SND_PCM_TIMER`, and channel-map control support. Runtime signals include successful `SNDRV_PCM_IOCTL_HW_REFINE/HW_PARAMS`, normal playback/capture read/write, no unexpected `invalid position` or `Lost interrupts?` logs, correct `poll()` wakeups at `avail_min`, correct XRUN transition on underrun/overrun, and correct behavior for nonblocking and signal-interrupted transfers. Driver-facing tests should exercise interleaved and noninterleaved transfers, mmap and non-mmap streams, explicit DMA sync, no-period-wakeup devices, pause/drain/reset interactions, and channel-map TLV reads.
