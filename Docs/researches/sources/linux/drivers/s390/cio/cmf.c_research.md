# Research: sources/linux/drivers/s390/cio/cmf.c

## Purpose
Implements the s390 Channel Measurement Facility for ccw devices. It allocates measurement blocks, enables/disables hardware updates, exposes per-device sysfs measurement data, and supports basic and extended measurement formats.

## Important APIs/Data Structures
`enum cmb_index` names readable counters/timers. `enum cmb_format` selects basic, extended, or autodetect mode. `struct cmb_operations` abstracts allocation, free, set, read, readall, and reset operations. `struct cmb_data` tracks hardware and copied blocks. Basic mode uses global `struct cmb_area` and `struct cmb`; extended mode uses cache-allocated `struct cmbe`. Exported APIs are `enable_cmf()`, `disable_cmf()`, `cmf_read()`, and `cmf_readall()`.

## Control Flow
`init_cmf()` selects basic or extended operations based on the module parameter and CSS characteristics. `enable_cmf()` allocates a measurement block, resets it, creates the `cmf` sysfs group, and updates the SCHIB measurement fields. `disable_cmf()` reverses those steps. Read paths either read current hardware counters or copy stable snapshots, waiting through temporary `DEV_STATE_CMFUPDATE`/`CMFCHANGE` states when a device is active.

## Dependencies
Depends on CIO config commit, ccw device locking/state, CSS characteristics, DMA/cache allocation, TOD clock conversion, sysfs, and the `schm` instruction for activating channel measurement.

## Integration Points
`device.c` exposes `cmb_enable` in ccw device sysfs and calls `__disable_cmf()` on remove/shutdown. Device FSM code calls `retry_set_schib()` and `cmf_retry_copy_block()` when deferred measurement operations can complete. CSS reboot handling disables subsystem-level channel measurement.

## Risks
Measurement state crosses hardware updates, device state transitions, and sysfs reads. Lock ordering between `cmb_area.lock` and `ccwlock` must remain consistent. Basic mode has a fixed global block count. Snapshot reads can return `-EAGAIN` before the first successful copy.

## Test/Build Signals
Build with s390 CMB/CIO support. Runtime signals include `Channel measurement facility initialized` log, `cmb_enable` sysfs behavior, basic/extended format selection, valid `cmf/*` attribute reads, recovery after disconnect, and hibernate resume reactivation via `cmf_reactivate()`.
