# Research: sources/linux/include/media/dvb_frontend.h

## Purpose
This header defines the DVB frontend kernel ABI for demodulators, tuners, SEC control, analog hybrid support, frontend property caching, registration, suspend/resume, and tuning algorithms.

## Important APIs/Data Structures
- `struct dvb_frontend_tune_settings`, `struct dvb_tuner_info`, and `struct analog_parameters` describe tuning ranges and analog tuning inputs.
- `enum dvbfe_algo` and `enum dvbfe_search` describe frontend tuning/search algorithm modes and outcomes.
- `struct dvb_tuner_ops`, `struct analog_demod_ops`, and `struct dvb_frontend_ops` are callback tables for tuner, analog demod, and digital demod/SEC behavior.
- `struct dtv_frontend_properties` caches DVBv5 tuning parameters and statistics across many delivery systems.
- `struct dvb_frontend` owns refcount, ops, adapter pointer, private pointers, property cache, callback hook, ID, and exit state.
- Public APIs include `dvb_register_frontend()`, `dvb_unregister_frontend()`, `dvb_frontend_detach()`, suspend/resume/reinitialize helpers, and `dvb_frontend_sleep_until()`.

## Control Flow
A driver fills `dvb_frontend.ops`, private pointers, and supported delivery systems, then registers it with a DVB adapter. Userspace tuning updates the property cache and the frontend core invokes tuner and demod callbacks according to the selected algorithm. Status and statistics are read through callback tables and cached DVBv5 stats. On removal, unregister stops the frontend device/thread, then detach calls release callbacks for SEC, tuner, analog demod, and demod private data.

## Dependencies
The header includes kernel scheduling, ioctl, I2C, module, errno, delay, mutex, slab, bitops, DVB frontend UAPI, and `media/dvbdev.h`.

## Integration Points
It is the main contract between DVB core, demodulator drivers, tuner drivers, hybrid analog support, satellite equipment control, and userspace frontend device nodes. `dvbdev.h` provides adapter/device registration underneath it.

## Risks
Lifecycle has two phases: unregister does not free demod/tuner memory, so drivers must call detach later. Units differ by delivery system: terrestrial/cable frequencies are in Hz while satellite values can be kHz in older callbacks. Legacy callbacks coexist with DVBv5 statistics and can diverge. I2C gate control is legacy and should not replace modern mux support in new code. Suspend/resume must restore SEC voltage/tone and retune behavior correctly.

## Test/Build Signals
Tests should register/unregister/detach frontends, tune each supported delivery system, exercise hardware/software/custom algorithms, read status/statistics, run suspend/resume and reinitialize paths, check analog hybrid callbacks, and validate DiSEqC/tone/voltage operations for satellite frontends.
