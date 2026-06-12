# Research: sources/linux/drivers/s390/cio/css.c

## Purpose
Implements the s390 Channel Subsystem bus. It discovers and registers subchannels, owns CSS devices, schedules slow-path evaluation after machine checks, provides CSS driver registration, manages CSS-level DMA pools, and initializes the core CIO stack.

## Important APIs/Data Structures
Globals include `css_init_done`, `max_ssid`, `channel_subsystems[]`, `cio_work_q`, and `slow_subchannel_set`. Key APIs include `for_each_subchannel()`, `for_each_subchannel_staged()`, `css_alloc_subchannel()`, `css_register_subchannel()`, `css_sch_device_unregister()`, `get_subchannel_by_schid()`, `css_update_ssd_info()`, `css_schedule_eval*()`, `css_complete_work()`, `css_driver_register()`, and CSS DMA helpers.

## Control Flow
`channel_subsystem_init()` calls `css_bus_init()`, creates the CIO workqueue, registers the I/O subchannel driver, registers early console subchannels, and schedules initial evaluation. `css_bus_init()` initializes CHSC, characteristics, MSS, CRW handling, the CSS bus, CSS device, reboot notifier, DMA pool, and default ISC. CRW events call `css_process_crw()`, which evaluates specific subchannels immediately or schedules slow-path work. The slow path scans known and unknown subchannels using an idset.

## Dependencies
Depends on CHSC initialization/facilities, CRW handling, CIO low-level SCHIB access, blacklist filtering, idset helpers, Linux driver core, workqueues, procfs, DMA/gen_pool, reboot notifiers, and I/O subchannel support from `device.c`.

## Integration Points
CSS drivers such as `io_subchannel` and `chsc_subchannel` register through this bus. `device.c` receives I/O subchannel probe/remove/event callbacks. `chsc.c` and `chp.c` use staged subchannel iteration and evaluation scheduling after path events. `/proc/cio_settle` waits for CRW and CSS work.

## Risks
Slow-path evaluation spans interrupts, workqueues, and driver core references; incorrect device ref handling can leak or use freed subchannels. Several helpers currently assume a single CSS (`MAX_CSS_IDX 0`, `css_by_id()`). Init failure cleanup must unwind partially registered bus/device/CRW state.

## Test/Build Signals
Build requires s390 CIO/CSS support. Runtime signals include CSS bus registration, `css0` device creation, initial subchannel scan, successful CSS driver binding, `/proc/cio_settle`, sysfs `rescan` and `cm_enable`, and stable behavior under CRW-triggered hotplug/reprobe.
