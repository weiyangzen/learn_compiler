# Research: sources/linux/sound/drivers/aloop.c

## Purpose

`aloop.c` implements the ALSA loopback PCM driver. It creates virtual sound cards with two PCM devices whose playback and capture sides are cross-connected, allowing userspace to capture samples written to the paired playback device. It supports jiffies-based timing, optional synchronization to another ALSA timer, mixer controls describing peer state, and procfs diagnostics.

## Important APIs/Data Structures

- `struct loopback` is the card-level state with two PCM devices, per-substream setup controls, cable pointers, and a timer-source string.
- `struct loopback_cable` links one playback/capture pair, holds runtime hardware constraints, active/pause flags, timer ops, and optional ALSA timer instance state.
- `struct loopback_pcm` is per-open runtime state, including buffer positions, period sizes, byte rate, sample alignment, drift state, jiffies timer, and noninterleaved channel buffer size.
- `struct loopback_ops` abstracts jiffies-timer and ALSA-sound-timer backends.
- PCM ops are `loopback_open()`, `loopback_close()`, `loopback_prepare()`, `loopback_trigger()`, and `loopback_pointer()`.
- Mixer controls expose rate shift, notify mode, peer active state, peer format, peer rate, peer channels, and peer access mode.

## Control Flow

Module initialization registers a platform driver and creates enabled platform devices. Probe creates an ALSA card, clamps substream count, stores the configured timer source, creates two full-duplex PCM devices, registers mixer controls and proc entries, and registers the card.

Opening a substream allocates `loopback_pcm`, finds or creates the paired cable, selects jiffies or ALSA timer ops, opens the timer backend if needed, installs dynamic hardware rules, and links the stream into the cable. Prepare initializes buffer positions, clears capture buffers, computes byte-rate state, and updates peer-visible hardware constraints. Trigger starts, stops, pauses, or resumes the selected stream and its timer backend, updating active controls for playback.

With the jiffies backend, a per-substream `timer_list` advances fractional byte positions based on elapsed jiffies, copies playback data to capture when both sides run, clears capture with silence when only capture runs, and calls `snd_pcm_period_elapsed()` on period boundaries. With the ALSA timer backend, one timer instance per cable receives timer callbacks, enforces period-size correspondence with timer resolution, advances by one period, and uses workqueue handling for master stop events to avoid lock-order deadlocks.

Closing stops backend timers, waits for peer format-change stop completion, unlinks streams, closes the cable-level timer when the final peer closes, and frees cable state.

## Dependencies

- ALSA PCM, control, info, timer, and card core APIs.
- Kernel platform-device, timer, jiffies, workqueue, mutex, spinlock, waitqueue, and module-parameter infrastructure.
- The ALSA timer core in `sources/linux/sound/core/timer.c` is used when `timer_source` is configured.
- Kconfig symbol `SND_ALOOP` selects `SND_PCM` and `SND_TIMER`.

## Integration Points

- Userspace sees `snd-aloop` cards with PCM devices 0 and 1 routed in opposite directions.
- Mixer controls report or alter loopback setup and notify userspace when peer format/rate/channels/access change.
- Procfs entries `cable#0`, `cable#1`, and `timer_source` expose runtime cable state and allow timer-source changes.
- The external timer path integrates with any ALSA timer identified by card name/index and device/subdevice.

## Risks

- Playback/capture format mismatch handling can stop capture while avoiding runtime lifetime races; `stop_count` and `stop_wait` are critical.
- Lock ordering between cable locks and ALSA timer locks is explicitly avoided by deferring MSTOP handling to workqueue.
- Noninterleaved copy paths must calculate per-channel offsets correctly.
- Timer-source parsing mutates temporary separators in the input string and depends on card references for name lookup.
- Resolution mismatch in ALSA timer mode produces XRUNs; users must configure matching period sizes.
- Drift compensation and rate-shift arithmetic depend on avoiding overflow in fractional conversions.

## Test/Build Signals

- Build with `CONFIG_SND_ALOOP=m/y` should produce `snd-aloop`.
- Runtime tests should open paired playback/capture streams, verify data transfer, exercise interleaved and noninterleaved formats, and confirm silence when capture runs alone.
- Trigger tests should cover start/stop/pause/resume, draining playback, format-change notification, and peer capture stop behavior.
- Timer tests should cover default jiffies timing and explicit `timer_source` using ALSA timer callbacks with period-size validation.
- Proc and mixer tests should verify control values, notifications, cable diagnostics, and timer-source read/write behavior.
