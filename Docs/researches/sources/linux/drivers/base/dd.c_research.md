# Research: sources/linux/drivers/base/dd.c

## Purpose
`dd.c` is the core device/driver binding engine. It owns deferred probe handling, explicit device-driver attach/detach flows, synchronous versus asynchronous probing, probe accounting, and the sysfs links that represent a bound driver.

## Important APIs/Data Structures
Deferred probe state lives in `deferred_probe_pending_list`, `deferred_probe_active_list`, `deferred_probe_mutex`, and `deferred_trigger_count`. Binding uses `driver_bound()`, `driver_sysfs_add()`, `device_bind_driver()`, `driver_probe_device()`, `device_attach()`, `driver_attach()`, `device_release_driver()`, and `driver_detach()`. `struct device_attach_data` tracks sync/async probing policy during matching sweeps. Exported helpers include `driver_deferred_probe_check_state()`, `wait_for_device_probe()`, `device_attach()`, `device_driver_attach()`, and `device_release_driver()`.

## Control Flow
The main bind path is `driver_match_device()` -> `driver_probe_device()` -> `__driver_probe_device()` -> `really_probe()`. `really_probe()` rejects blocked probing, checks supplier links, binds pinctrl and DMA configuration, adds driver sysfs links, activates PM domains, invokes bus or driver `probe`, adds per-driver groups, optionally publishes `state_synced`, and finally calls `driver_bound()`. Failures unwind sysfs, DMA, PM-domain, device-link, drvdata, and devres state. Deferred probe retries are scheduled by `driver_deferred_probe_trigger()` and processed by `deferred_probe_work_func()`. Late init enables deferred probing globally and starts an eventual timeout warning pass.

## Dependencies
The file relies on driver-core internals from `base.h`, power/runtime PM support, PM domains, pinctrl, async execution, device links, debugfs, and bus notification infrastructure. It assumes `struct device_private` and driver-private klist state are already initialized by other driver-core layers.

## Integration Points
Every bus and driver using the generic driver core flows through this file. Bus methods such as `.match`, `.probe`, `.remove`, `.dma_configure`, and `.dma_cleanup` directly alter behavior. PM domains, device links, deferred suppliers, sysfs users, and optional devcoredump callbacks all hook into the attach/remove lifecycle here.

## Risks
This file handles complex concurrency: async probing, device removal races, deferred lists, and parent-lock ordering. Bugs here can leave devices half-bound, leak devres state, or deadlock around parent locks and consumer unbinds. The positive-error convention from `driver_probe_device()` is easy to misuse if callers expect standard negative errno values.

## Test/Build Signals
Key feature gates include `CONFIG_DEBUG_TEST_DRIVER_REMOVE`, `CONFIG_DEV_COREDUMP`, `CONFIG_MODULES`, and init-time `driver_async_probe=` handling. Observable runtime signals are sysfs `driver` links, debugfs `devices_deferred`, timeout warnings for pending probes, and `initcall_debug` probe timing logs. Successful operation also depends on `probe_count` reaching zero for `wait_for_device_probe()`.
