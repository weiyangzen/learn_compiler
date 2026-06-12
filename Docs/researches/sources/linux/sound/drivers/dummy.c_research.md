# Research: sources/linux/sound/drivers/dummy.c

## Purpose

`dummy.c` implements the ALSA dummy sound card driver. It provides virtual PCM playback/capture devices that discard or fake audio buffers, simulated timing with jiffies or hrtimers, model-specific hardware constraints, mixer controls, optional debug procfs configuration, and platform-device based card instantiation for testing ALSA userspace and PCM behavior.

## Important APIs/Data Structures

- `struct snd_dummy` is card state with a card pointer, optional model, PCM hardware template, mixer lock, mixer/capture arrays, I/O box state, and pointers to CD controls.
- `struct dummy_model` describes model-specific PCM constraints and hardware limits.
- `struct dummy_timer_ops` abstracts timer creation, preparation, start/stop, free, and pointer callbacks.
- `struct dummy_systimer_pcm` implements jiffies-driven PCM position and period accounting.
- `struct dummy_hrtimer_pcm` implements high-resolution timer-driven period callbacks under `CONFIG_HIGH_RES_TIMERS`.
- PCM ops include `dummy_pcm_open()`, `dummy_pcm_close()`, `dummy_pcm_hw_params()`, `dummy_pcm_prepare()`, `dummy_pcm_trigger()`, and `dummy_pcm_pointer()`, with fake-buffer variants for copy/silence/page callbacks.
- Mixer controls include volume and capture switches for Master, Synth, Line, Mic, CD, plus an External I/O Box selector.

## Control Flow

Module initialization registers the platform driver, optionally allocates shared fake pages, and creates enabled platform devices. Probe creates an ALSA card, resolves the optional model name, creates the requested number of PCM devices and substreams, applies model-specific hardware limits, validates mixer volume bounds, creates mixer controls, initializes optional debug procfs, and registers the card.

Opening a PCM substream selects the timer backend: hrtimer when configured and available, otherwise jiffies. The backend allocates runtime private data and installs itself through the first field of the private structure. Runtime hardware is copied from the card template, then adjusted by PCM device number to expose noninterleaved or non-mmap variants. Optional model constraints are applied per stream.

Prepare initializes timer periods and positions. Trigger delegates start/stop to the selected timer ops. Pointer reads current synthetic position. In fake-buffer mode, mmap maps one zeroed page per stream and copy/silence are no-ops; otherwise managed continuous DMA buffers are allocated by the PCM core.

Mixer controls read/write protected arrays under `mixer_lock`. The External I/O Box control toggles CD control activity and sends ALSA control-info notifications.

## Dependencies

- ALSA core, PCM, control, TLV, rawmidi header inclusion, info, and initval APIs.
- Kernel platform device, jiffies timer, optional hrtimer, module parameter, allocation, and power-management helpers.
- Kconfig symbol `SND_DUMMY` selects `SND_PCM`; hrtimer support depends on `CONFIG_HIGH_RES_TIMERS`.
- Optional debug procfs behavior depends on both `CONFIG_SND_DEBUG` and `CONFIG_SND_PROC_FS`.

## Integration Points

- Userspace sees one or more `snd-dummy` cards with configurable PCM devices/substreams.
- ALSA PCM middle-layer tests can exercise mmap, no-mmap, interleaved, noninterleaved, buffer, trigger, and pointer behavior.
- Mixer controls provide a simple control surface for ALSA control API testing.
- Debug procfs can inspect and modify the PCM hardware template at runtime in debug builds.
- Power-management callbacks update ALSA card power state on suspend/resume.

## Risks

- `fake_buffer` maps the same zero page for a stream; this is intentional but not representative of real DMA memory.
- Timer callbacks can race with trigger stop and XRUN/drain paths; hrtimer code uses an atomic running flag and cancellation rules.
- Model constraints are partial and emulate selected cards only at the ALSA constraint level.
- `snd_dummy_capsrc_put()` uses an `&&` condition for change detection, so single-channel changes may not report a changed value even though state is updated.
- Module parameters are global arrays; invalid counts are clamped, but unusual combinations can expose edge cases in PCM setup.

## Test/Build Signals

- Build should produce `snd-dummy` when `CONFIG_SND_DUMMY` is enabled, with optional hrtimer code under `CONFIG_HIGH_RES_TIMERS`.
- Runtime tests should cover card creation, multiple PCM devices/substreams, both fake and managed buffers, hrtimer and jiffies timing, trigger/pointer behavior, and period elapsed delivery.
- Mixer tests should cover volume clamping, capture switches, External I/O Box activation notifications, and configured min/max validation.
- Debug builds should validate procfs read/write of hardware fields.
