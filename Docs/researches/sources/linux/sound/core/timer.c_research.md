# Research: sources/linux/sound/core/timer.c

## Purpose

`timer.c` implements the ALSA timer core. It manages registered timer devices, timer instances opened by kernel clients, master/slave timer routing, the global system timer, `/dev/snd/timer` userspace ABI, optional userspace-driven timers, procfs reporting, and module initialization for the timer character device.

## Important APIs/Data Structures

- `struct snd_timer` represents a hardware or virtual timer with `hw` callbacks, device identity, active/open/ack lists, locking, and optional card ownership.
- `struct snd_timer_instance` is the per-client open handle used by kernel clients and userspace timer files. Important fields include `flags`, `ticks`, `cticks`, `pticks`, callbacks, master/slave list heads, and private data.
- `struct snd_timer_user` stores `/dev/snd/timer` state: selected instance, read queue, timestamped-read mode, filter mask, overrun counters, waitqueue, fasync state, and ioctl mutex.
- Exported kernel APIs include `snd_timer_instance_new()`, `snd_timer_instance_free()`, `snd_timer_open()`, `snd_timer_close()`, `snd_timer_start()`, `snd_timer_stop()`, `snd_timer_continue()`, `snd_timer_pause()`, `snd_timer_interrupt()`, `snd_timer_notify()`, `snd_timer_new()`, and global timer helpers.
- Internal lists track registered timers, unattached slave instances, and master instances able to accept slaves.
- Module parameters are `timer_limit` and `timer_tstamp_monotonic`.

## Control Flow

Registration starts with `snd_timer_new()`, which allocates a timer, initializes lists/work, and optionally attaches it to an ALSA card as `SNDRV_DEV_TIMER`. `snd_timer_dev_register()` validates hardware callbacks and inserts the timer in sorted global order. `alsa_timer_init()` creates the core timer device, registers the built-in system timer, registers `/dev/snd/timer`, and initializes procfs.

Opening a timer uses `snd_timer_open()`. Slave opens are parked on `snd_timer_slave_list` until a matching master appears. Master opens find a registered timer, optionally request a module, take module/card references, call the hardware open callback for the first opener, link the instance, and attach matching slaves. Closing stops the instance, waits for active callbacks, removes slave links, calls the hardware close callback for the last opener, and drops references outside the global mutex when needed.

Start, stop, continue, and pause split into master and slave paths. Master paths hold `timer->lock`, update instance flags and active lists, call hardware `start`/`stop`, and notify control callbacks. Slave paths use `slave_active_lock` plus the master timer lock to join or leave the master's slave-active list.

`snd_timer_interrupt()` is called by timer hardware. It updates active instances, computes expired ticks, moves callbacks to fast or slow ack lists, reschedules/restarts/stops the underlying hardware, runs fast callbacks under controlled lock dropping, and queues work for slow callbacks. The built-in system timer drives this path from a `timer_list`.

The userspace ABI is implemented by file operations. `open` allocates `snd_timer_user`, `ioctl` selects timers and sets parameters/status, callbacks enqueue `snd_timer_read` or timestamped events, `read` drains the queue with blocking/nonblocking semantics, `poll` reports queue/disconnect state, and `release` closes/free resources. With `CONFIG_SND_UTIMER`, `SNDRV_TIMER_IOCTL_CREATE` creates an anon-inode timer fd that advances by explicit trigger ioctls.

## Dependencies

- ALSA core headers: `<sound/core.h>`, `<sound/timer.h>`, `<sound/control.h>`, `<sound/info.h>`, `<sound/minors.h>`, and `<sound/initval.h>`.
- Kernel infrastructure: lists, mutexes, spinlocks, workqueues, waitqueues, timers, anon inodes, IDA/IDR-style allocation, module autoloading, and user-copy helpers.
- Optional features depend on `CONFIG_MODULES`, `CONFIG_SND_PROC_FS`, `CONFIG_COMPAT`, `CONFIG_SND_UTIMER`, `CONFIG_SND_HRTIMER`, and OSS info compatibility macros.
- `timer_compat.c` is included directly under `CONFIG_COMPAT`.

## Integration Points

- Hardware timer providers register `struct snd_timer` objects and call `snd_timer_interrupt()` or `snd_timer_notify()`.
- PCM, loopback, sequencer, and other ALSA clients open timer instances and receive callbacks through `snd_timer_instance`.
- `/dev/snd/timer` exposes timer discovery, selection, parameter control, status, read queues, async notification, and optional userspace-driven timers.
- Procfs entry `timers` reports registered timers and open clients when enabled.
- Module aliases bind the ALSA timer minor and `snd/timer` device name to this module.

## Risks

- The code has several lock domains: `register_mutex`, `timer->lock`, `slave_active_lock`, `tu->qlock`, and ioctl mutexes. Wrong lock ordering can deadlock with callbacks or slave relinking.
- Callback teardown is delicate because close waits for `SNDRV_TIMER_IFLG_CALLBACK` while callbacks can drop and reacquire `timer->lock`.
- Master/slave relinking must keep `num_instances`, active lists, and `timeri->timer/master` consistent.
- Userspace queue mode changes must reallocate the correct queue type before any timer is selected.
- Timer periods below minimum thresholds are rejected; changing validation can expose excessive interrupt rates.
- `CONFIG_SND_UTIMER` creates user-triggerable global timers, so ID lifetime, anon fd cleanup, and trigger rate behavior need care.

## Test/Build Signals

- Build coverage should include baseline ALSA timer, `CONFIG_COMPAT`, `CONFIG_SND_PROC_FS`, and `CONFIG_SND_UTIMER` combinations.
- Runtime signals include successful creation of `/dev/snd/timer`, visible `timers` proc output, and registered system timer `G0`.
- ABI tests should cover timer enumeration, select/info/params/status, blocking and nonblocking reads, timestamped read formats, poll/fasync, disconnect wakeups, and invalid parameter rejection.
- Kernel clients should exercise master/slave matching, start/stop/pause/continue, callback queue overruns, slow callback work, and module/card removal while handles are open.
