# Research: sources/linux/drivers/thunderbolt/domain.c

## Purpose
`domain.c` implements the Thunderbolt domain device and service bus glue. It allocates domains, registers the `thunderbolt` bus, matches/probes/removes Thunderbolt services, exposes domain sysfs attributes, owns control-channel lifetime, dispatches asynchronous events to connection managers, and wraps connection-manager operations for authorization, path management, suspend/resume, and initialization/exit.

## Important APIs/Data Structures
- `tb_domain_ida` allocates numeric domain indices.
- `tb_bus_type` defines the `thunderbolt` bus with service match/probe/remove/shutdown callbacks.
- `tb_domain_type` defines domain device release handling.
- Domain sysfs attributes include `boot_acl`, `deauthorization`, `iommu_dma_protection`, and `security`; visibility of `boot_acl` depends on connection-manager support.
- Public lifecycle APIs include `tb_domain_alloc()`, `tb_domain_add()`, `tb_domain_remove()`, suspend/resume/freezing/runtime PM helpers, `tb_domain_init()`, and `tb_domain_exit()`.
- Public operation wrappers include switch approval/disapproval/key challenge, PCIe path disconnect, XDomain path approval/disconnect, and all-path disconnect.

## Control Flow
Domain allocation checks register structure sizes, allocates `struct tb` plus connection-manager private data, initializes the domain lock, allocates an ID, creates an ordered workqueue, allocates the control channel with `tb_domain_event_cb()`, and initializes the domain device. Adding a domain starts the control channel under `tb->lock`, runs `cm_ops->driver_ready()`, adds the domain device, calls `cm_ops->start()`, releases the lock so event processing can proceed, and enables runtime PM/autosuspend.

Removal locks the domain, calls connection-manager stop, stops control traffic, flushes the workqueue, runs optional deinit, and unregisters the device. Suspend/freeze/runtime suspend variants call corresponding connection-manager hooks and stop the control channel at noirq/runtime stages; resume/thaw/runtime resume start the control channel before invoking resume hooks.

Service matching compares protocol key, ID, version, and revision according to each service driver's `match_flags`. Probe and remove unwrap `struct tb_service_driver` and dispatch to driver callbacks. Control-channel events are routed to XDomain request handling when enabled or to `cm_ops->handle_event()`.

## Dependencies
This file depends on Linux device/bus/sysfs/runtime PM infrastructure, IDA, random bytes, SHA-256 HMAC helpers, crypto constant-time comparison, and Thunderbolt core declarations from `tb.h`. It uses control-channel APIs from `ctl.c`, debugfs init/exit, ACPI init/exit, XDomain init/exit and path APIs, NVM exit, and connection-manager operation tables supplied by other files.

## Integration Points
Connection managers such as ICM call `tb_domain_alloc()` and fill `tb->cm_ops`. NHI probe code adds/removes domains through this interface. Service drivers such as `dma_test.c` register on `tb_bus_type`. XDomain code depends on domain event dispatch and path approval wrappers. Debugfs and ACPI are initialized and torn down from domain init/exit.

## Risks
- `tb_domain_add()` starts the control channel before the domain is fully added; the lock is intentionally held to block hotplug processing, so connection-manager callbacks must respect that ordering.
- Authorization wrappers require parent switches to be authorized before child approval; callers must maintain correct topology parentage.
- Secure challenge approval depends on random challenge generation, firmware response, HMAC-SHA256 using `sw->key`, and constant-time comparison; missing keys or stale switch state cause rejection.
- Runtime PM transitions stop/start the control channel; in-flight requests must be quiesced by higher layers.
- `tb_domain_exit()` calls `tb_nvm_exit()` even though init does not call a visible matching init in this file, so global teardown order depends on broader Thunderbolt initialization.

## Test/Build Signals
Build signals include successful compilation of the bus type, device attributes, and crypto calls. Runtime signals include registration of the `thunderbolt` bus, creation of `domainN` devices with correct sysfs attributes, successful service driver probe/remove, working suspend/resume and runtime PM cycles, and correct switch/XDomain authorization behavior through connection-manager callbacks.
