# Research: sources/linux/sound/core/pcm.c

## Purpose
`pcm.c` is the ALSA midlevel PCM device manager. It creates PCM devices and substreams, registers user-visible playback/capture devices, handles control-device PCM discovery ioctls, exposes procfs/sysfs metadata, manages substream attach/detach runtime allocation, and provides registration notifications for OSS emulation.

## Important APIs and Data Structures
- Global `snd_pcm_devices` tracks registered non-internal PCM devices under `register_mutex`.
- `snd_pcm_control_ioctl()` implements control ioctls for next PCM device, PCM info, and preferred subdevice.
- `snd_pcm_new_stream()`, `snd_pcm_new()`, and `snd_pcm_new_internal()` create stream/substream structures.
- `snd_pcm_attach_substream()` allocates a `struct snd_pcm_runtime`, mmap status/control pages, waitqueues, and initial state.
- `snd_pcm_detach_substream()` releases runtime resources and detaches timer-visible runtime state safely.
- `snd_pcm_dev_register()` and `snd_pcm_dev_disconnect()` register/unregister device nodes and handle disconnect state transitions.
- `snd_pcm_notify()` lets OSS emulation observe PCM register/unregister/disconnect events.

## Control Flow
Driver code creates a PCM with `snd_pcm_new()` or `_internal`, then sets operators elsewhere. During device registration, `snd_pcm_dev_register()` inserts the PCM into the sorted global list, registers playback/capture device nodes, initializes timers, and notifies OSS listeners.

User opens ultimately attach a substream through `snd_pcm_attach_substream()`. It enforces stream validity, preferred subdevice selection, half-duplex constraints, busy checks, append-mode attach semantics, and runtime allocation. Close paths call `snd_pcm_detach_substream()` to release runtime-owned memory and update substream counters.

Disconnect removes the PCM from the global list, marks active runtimes disconnected under stream locks, wakes sleepers, sync-stops substreams, notifies OSS, unregisters device nodes, and frees channel-map controls.

## Dependencies
- Core ALSA objects from `<sound/core.h>`, `<sound/pcm.h>`, `<sound/timer.h>`, `<sound/control.h>`, and `<sound/info.h>`.
- File operations `snd_pcm_f_ops[]` are defined in the native PCM implementation outside this file.
- Optional OSS notification paths depend on `CONFIG_SND_PCM_OSS`.
- Procfs and verbose runtime reporting depend on `CONFIG_SND_PROC_FS` and `CONFIG_SND_VERBOSE_PROCFS`.

## Integration Points
- Registers control ioctls at module init and unregisters them at exit.
- Exposes `/proc/asound/pcm` and per-stream/per-substream proc entries.
- Device registration uses ALSA minor/device infrastructure and `snd_register_device()`.
- PM suspend callback calls `snd_pcm_suspend_all()` unless the PCM opts out.
- OSS emulation receives lifetime events through `snd_pcm_notify()`.

## Risks
- Runtime allocation spans multiple resources; partial failures must free mmap status/control pages correctly.
- Disconnect must coordinate global registration locks, open mutexes, stream locks, waitqueues, and sync-stop behavior.
- Preferred subdevice and append-mode handling affects multi-client behavior and can return legacy-sensitive errors.
- Procfs readers inspect runtime state while opens/closes may occur, so open mutex coverage is important.

## Test and Build Signals
- Build with `CONFIG_SND_PCM`, plus optional `CONFIG_SND_PCM_OSS`, `CONFIG_SND_PROC_FS`, `CONFIG_SND_VERBOSE_PROCFS`, and `CONFIG_SND_PCM_XRUN_DEBUG`.
- Exercise PCM creation for playback-only, capture-only, duplex, internal, and multi-substream devices.
- Runtime signals include correct `/proc/asound/pcm`, per-substream `hw_params`, `sw_params`, `status`, sysfs `pcm_class`, control `SNDRV_CTL_IOCTL_PCM_INFO`, and disconnect wakeups.
