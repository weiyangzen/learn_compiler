# Research: sources/linux/sound/core/oss/pcm_oss.c

## Purpose
`pcm_oss.c` implements the ALSA OSS `/dev/dsp` compatibility layer. It maps OSS open/read/write/ioctl/mmap/poll behavior onto ALSA PCM substreams, translates OSS formats and fragment settings into ALSA hardware/software parameters, optionally inserts OSS conversion plugins, and registers OSS PCM minor devices when ALSA PCM devices appear.

## Important APIs and Data Structures
- Module parameters `dsp_map`, `adsp_map`, and `nonblock_open` control OSS minor mapping and busy-open behavior.
- `struct snd_pcm_oss_file` owns the playback/capture substreams attached to one OSS file descriptor.
- `runtime->oss` stores OSS emulation state: requested format/rate/channels, fragment sizing, plugin list, staging buffer, trigger state, byte counters, mmap size, and `params_lock`.
- OSS format helpers `snd_pcm_oss_format_from()` and `snd_pcm_oss_format_to()` translate `AFMT_*` values to `snd_pcm_format_t`.
- Public plugin-facing transfer entry points `snd_pcm_oss_write3()`, `snd_pcm_oss_read3()`, `snd_pcm_oss_writev3()`, and `snd_pcm_oss_readv3()` bridge plugin I/O into ALSA kernel PCM transfers.
- File operations are gathered in `snd_pcm_oss_f_reg` and route to `snd_pcm_oss_open`, `release`, `read`, `write`, `poll`, `mmap`, and `ioctl`.

## Control Flow
Open looks up the OSS minor, pins the card/module, applies per-task procfs setup, and opens one or both ALSA substreams through `snd_pcm_open_substream()`. `snd_pcm_oss_init_substream()` initializes defaults such as 8 kHz mono and a default OSS format based on the minor.

Parameter changes are lazy. Setters mark `runtime->oss.params`, and `snd_pcm_oss_make_ready()` calls `snd_pcm_oss_change_params_locked()` before I/O. That path chooses hardware params, optionally selects a plugin slave format, computes period and buffer sizes, issues ALSA `HW_PARAMS`/`SW_PARAMS`, builds plugins, allocates the OSS period buffer, and prepares silence handling.

Read/write calls use `snd_pcm_oss_read1()` and `snd_pcm_oss_write1()`, which serialize via `params_lock`, handle partial fragments in `runtime->oss.buffer`, call `snd_pcm_oss_read2()`/`write2()`, and then either use direct ALSA transfer or the plugin chain. Sync, reset, trigger, delay, space, pointer, format, channel, and fragment operations are implemented through `snd_pcm_oss_ioctl()`.

Registration is notification-driven. `alsa_pcm_oss_init()` registers `snd_pcm_oss_notify`; callbacks create/disconnect/unregister OSS minors for ALSA PCM devices and initialize/remove OSS procfs setup entries.

## Dependencies
- ALSA PCM core APIs from `<sound/pcm.h>`, `<sound/pcm_params.h>`, and kernel PCM ioctls.
- OSS ABI definitions from `<linux/soundcard.h>`.
- Optional OSS plugin chain from `pcm_plugin.h` under `CONFIG_SND_PCM_OSS_PLUGINS`.
- Mixer OSS forwarding when `CONFIG_SND_MIXER_OSS` is reachable.
- Procfs setup support under `CONFIG_SND_VERBOSE_PROCFS`.

## Integration Points
- Called by VFS through registered OSS PCM minors.
- Uses `snd_pcm_notify()` from `pcm.c` to follow ALSA PCM device lifetime.
- Builds format/rate/channel plugins through `snd_pcm_plug_format_plugins()` and appends or inserts `snd_pcm_plugin_build_io()` plugins.
- Delegates real data movement to `__snd_pcm_lib_xfer()`, `snd_pcm_kernel_readv/writev()`, and ALSA PCM ioctls.
- Exposes `/proc` OSS setup controls that influence future OSS opens by task name.

## Risks
- Lock ordering is delicate: mmap uses a trylock to avoid deadlock with user-copy paths that already hold `mmap_lock`.
- OSS byte counts and ALSA frame counts differ when plugins or non-identical buffers are active; conversions in `snd_pcm_oss_bytes()` and `snd_pcm_alsa_frames()` must remain consistent.
- Partial-fragment buffering can return short writes or `-EAGAIN` in nonblocking mode; regressions affect legacy applications.
- Compat ioctl handling assumes most OSS ioctls are layout-compatible and forwards through `compat_ptr()`.
- Plugin and staging buffers are manually released on parameter failure; missed cleanup would leak kernel memory.

## Test and Build Signals
- Build coverage depends on `CONFIG_SND_PCM_OSS`, with additional paths under `CONFIG_SND_PCM_OSS_PLUGINS`, `CONFIG_COMPAT`, `CONFIG_SND_VERBOSE_PROCFS`, and `CONFIG_SND_MIXER_OSS`.
- Useful runtime checks include opening `/dev/dsp` for playback/capture, changing `SNDCTL_DSP_SPEED`, `SNDCTL_DSP_SETFMT`, `SNDCTL_DSP_CHANNELS`, `SNDCTL_DSP_SETFRAGMENT`, mmap mode, and duplex trigger ioctls.
- Plugin paths are exercised when requested OSS parameters do not match slave ALSA hardware parameters.
