# Research: sources/linux/drivers/media/dvb-core/dvb_frontend.c

## Purpose

This file implements the DVB frontend tuning character device and core frontend lifecycle. It translates DVBv3 and DVBv5 tuning APIs, manages frontend property cache state, runs the tuning/search kthread, delivers frontend events, handles DiSEqC/tone/voltage/statistics ioctls, coordinates multi-frontend adapter sharing, and registers/unregisters frontend devices.

## Important APIs/data structures

- `struct dvb_frontend_private` stores the frontend device, event queue, kthread/semaphore/wait queue, tuning state, cached output parameters, release timeout, DiSEqC state, software zigzag fields, and optional media pipeline.
- Tuning state bits include `FESTATE_IDLE`, `FESTATE_RETUNE`, fast/slow tuning and zigzag states, `FESTATE_TUNED`, `FESTATE_DISEQC`, and `FESTATE_ERROR`.
- DVBv3/v5 conversion helpers include `dvbv3_type()`, `dtv_property_cache_sync()`, `dtv_property_legacy_params_sync()`, `dvbv5_set_delivery_system()`, `dvbv3_set_delivery_system()`, and `emulate_delivery_system()`.
- Main exported APIs are `dvb_register_frontend()`, `dvb_unregister_frontend()`, `dvb_frontend_detach()`, `dvb_frontend_suspend()`, `dvb_frontend_resume()`, `dvb_frontend_reinitialise()`, and `dvb_frontend_sleep_until()`.
- Userspace operations are in `dvb_frontend_fops`: ioctl, compat ioctl, poll, open, and release.

## Control flow

Registration allocates private state, initializes refcounting, semaphores, wait queues, event mutexes, records the adapter, registers a `DVB_DEVICE_FRONTEND`, and initializes `dtv_property_cache` using the first supported delivery system.

Opening the frontend enforces adapter multi-frontend sharing rules, optionally takes TS bus control, calls `dvb_generic_open()`, enables a media-controller source for writable opens, starts the frontend kthread, clears event indices, and takes a frontend reference. Release records the time of writable close, releases generic device users, wakes the thread if the device became idle, disables media-controller source and TS bus control when final users leave, and drops the reference.

The kthread initializes demod/tuner hardware and then sleeps on its wait queue. On wakeup it handles reinitialization, then runs either hardware, software, or custom frontend algorithms. Hardware algorithms call driver `tune()`. Software algorithms perform zigzag/autoinversion retunes using `set_frontend()` and status reads. Custom algorithms invoke driver `search()` and track status. Status changes are queued as frontend events for `poll()`/`FE_GET_EVENT`.

Ioctl handling is serialized by `fepriv->sem`, denies tuning-affecting ioctls on read-only opens, and routes commands through `dvb_frontend_handle_ioctl()`. DVBv5 `FE_SET_PROPERTY` updates the property cache and `DTV_TUNE` calls `dtv_set_frontend()`. DVBv3 `FE_SET_FRONTEND` maps delivery systems, syncs legacy parameters into the cache, and tunes. Read paths return cached or driver-refreshed properties/statistics.

## Dependencies

This file depends on `media/dvb_frontend.h`, `media/dvbdev.h`, DVB API version headers, kthreads/freezer support, wait queues, semaphores, polling, compat user-copy support, nospec array indexing, jiffies/ktime timing, and media-controller support when enabled. It depends on frontend driver callbacks in `fe->ops` and nested tuner/analog operations.

## Integration points

Adapter drivers call `dvb_register_frontend()` after attaching demod/tuner operations and call `dvb_unregister_frontend()`/`dvb_frontend_detach()` during teardown. `dvbdev.c` registers the frontend character device and optional media entity. Media-controller source enable/disable integrates frontend opens with tuner pipelines. The demux/media graph consumes the frontend as the TS source. Suspend/resume paths call frontend and tuner callbacks while preserving tone/voltage settings.

## Risks

The largest risks are state-machine races and API compatibility. The kthread, ioctls, open/release, suspend/resume, and unregister paths all mutate shared exit/state/cache fields. DVBv3 emulation over DVBv5 delivery systems can choose unexpected delivery systems if driver `ops.delsys` ordering is wrong. Read-only ioctl gating is security- and behavior-sensitive because some read-looking ioctls affect tuning. Software zigzag temporarily mutates the cache and restores it, so driver callbacks must not retain inconsistent intermediate data. Multi-frontend sharing can return `-EBUSY` or wait, and bugs can strand the shared `mfe_dvbdev`.

## Test/build signals

Build signals include successful compilation with and without `CONFIG_COMPAT` and media-controller DVB enabled, plus no missing frontend operation fields in drivers. Runtime signals include `/dev/dvb/adapterN/frontendM` creation, successful `FE_GET_INFO`, DVBv5 `FE_SET_PROPERTY`/`DTV_TUNE`, DVBv3 `FE_SET_FRONTEND`, event polling, status/statistics reads, DiSEqC/tone/voltage calls, suspend/resume retune, and clean unregister while closed/open. Important stress tests include read-only monitor clients, multi-frontend contention, frontend removal during blocking event reads, and devices using HW, SW, and CUSTOM tuning algorithms.
