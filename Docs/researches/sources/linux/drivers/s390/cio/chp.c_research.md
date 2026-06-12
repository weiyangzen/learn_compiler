# Research: sources/linux/drivers/s390/cio/chp.c

## Purpose
Implements channel-path device management for s390 common I/O. It discovers channel paths, exposes their sysfs attributes, tracks logical online/offline and configure state, reacts to channel-path CRWs, and bridges channel-path changes into CHSC/CSS subchannel revalidation.

## Important APIs/Data Structures
`struct channel_path` instances are allocated by `chp_new()` and stored in `channel_subsystem.chps`. `chp_get_status()`, `chp_get_sch_opm()`, `chp_is_registered()`, `chp_get_chp_desc()`, `chp_update_desc()`, `chp_info_get_status()`, and `chp_ssd_get_mask()` are the main exported/internal interfaces. The file also owns `chp_cfg_task[][]`, `cfg_lock`, `cfg_work`, `cfg_wait_queue`, and cached SCLP `chp_info` status.

## Control Flow
`chp_init()` registers a CRW handler for `CRW_RSC_CPATH`, reads SCLP channel-path status, and registers configured or standby paths. Sysfs `status` writes call `s390_vary_chpid()`, which changes the logical state and calls `chsc_chp_vary()`. Sysfs `configure` writes queue SCLP configure/deconfigure work in `cfg_func()`, which updates SCLP state and notifies CHSC online/offline handling. `chp_process_crw()` creates paths or marks them offline/online based on channel-path CRW event codes.

## Dependencies
Depends on SCLP channel-path information/configuration, CRW handling, CSS device registration, CHSC channel-path description commands, CIO debug logging, workqueues, sysfs device attributes, and s390 `chp_id` helpers.

## Integration Points
Channel-path sysfs devices are children of the CSS device. `chsc.c` calls `chp_new()`, `chp_update_desc()`, and `chp_ssd_get_mask()` during event processing. `device.c` uses `chp_ssd_get_mask()` through its channel-path event path to update I/O subchannels and ccw devices.

## Risks
`chpid_to_chp()` currently maps through `css_by_id()` which is single-CSS oriented, so multi-CSS assumptions are constrained. Status/configure operations are asynchronous and must stay synchronized with `cfg_lock`, `info_lock`, and slow-path CSS work. Measurement sysfs reads assume CSS measurement buffers exist when measurement attributes are installed.

## Test/Build Signals
Build depends on s390 CIO, SCLP, CRW, CHSC, and sysfs support. Useful signals are successful `subsys_initcall(chp_init)`, channel-path sysfs creation, `status`/`configure` sysfs write behavior, CRW path-add/path-remove handling, and CMG measurement attribute creation/removal when CSS channel measurement is enabled.
