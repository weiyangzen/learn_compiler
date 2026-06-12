# Research: sources/linux/drivers/platform/surface/aggregator/core.c

## Purpose
`core.c` is the Surface Serial Hub serdev driver and module entry point for the Surface Aggregator subsystem. It binds to the SAM-over-SSH serial device, creates and starts the SSAM controller, handles global controller lookup/linking, exposes firmware version sysfs, manages PM/shutdown notifications, and registers the optional client bus and caches during module init.

## Important APIs and Data Structures
- Static `__ssam_controller` plus spinlock provide the system-wide main controller reference.
- `ssam_get_controller()`, `ssam_client_link()`, and `ssam_client_bind()` are exported helpers for clients to obtain/lifetime-bind the controller.
- Serdev callbacks `ssam_receive_buf()` and `ssam_write_wakeup()` forward serial data and TX wakeups into controller helpers.
- Sysfs attribute `sam/firmware_version` reads firmware version through `ssam_get_firmware_version()`.
- ACPI setup reads UART CRS resources in `ssam_serdev_setup_via_acpi_crs()`; fallback setup uses fixed UART defaults for non-ACPI/DT.
- PM callbacks send display and D0 entry/exit notifications, arm/disarm wake IRQs, suspend/resume the controller, and handle hibernation notifier restore.
- `ssam_serial_hub_probe()` and `ssam_serial_hub_remove()` own controller allocation, startup, registration, IRQ/sysfs setup, shutdown, and final reference drop.
- `ssam_core_init()` registers the bus, packet cache, event item cache, and serdev driver; exit tears them down in reverse.

## Control Flow
Probe validates ACPI GPIO resources when present, allocates the controller, initializes it, opens and configures serdev, starts the controller, logs firmware version, sends D0-entry and display-on notifications, creates sysfs, sets up IRQ, publishes the main controller reference, and clears ACPI dependencies. Removal first clears the global controller reference, frees IRQ/sysfs, removes child clients, sends display-off and D0-exit notifications, shuts down the controller, closes serdev, unlocks, and drops the controller reference.

During suspend and hibernation, PM callbacks notify the EC, manage wake IRQ state, and transition the controller state. During resume/restore, they resume the controller, notify D0-entry/display-on, and restore registered notifiers after hibernation poweroff.

## Dependencies
- Linux serdev, ACPI, GPIO consumer, PM, platform device, sysfs, kref, module, OF, and units APIs.
- Public SSAM controller/device headers.
- Local `bus.h` and `controller.h`.
- Tracepoints are instantiated here with `CREATE_TRACE_POINTS`.

## Integration Points
- Registers as serdev driver `surface_serial_hub` with ACPI ID `MSHW0084` and OF compatible `microsoft,surface-sam`.
- Calls into `controller.c` for lifecycle, requests, PM notifications, notifiers, and IRQ handling.
- Calls `ssam_bus_register()`/`ssam_bus_unregister()` through `bus.h`, using real functions or stubs depending on config.
- Uses `ssam_remove_clients()` during removal so bus-created client devices are removed before controller shutdown.

## Risks
- `ssam_client_bind()` returns a controller pointer after dropping its explicit reference, relying on the device link lifetime guarantee; callers must stay within the bound driver lifetime.
- Probe has many staged resources and must unwind in the correct order to avoid open serdev devices, live sysfs, or leaked controller references.
- PM paths intentionally log and continue for some restore failures, so client functionality can depend on later recovery.
- DT path registers a platform hub device manually and returns directly on registration error, which must be considered in resource ownership.
- Global controller singleton assumes only one provider; `WARN_ON(status)` marks duplicate providers unexpected.

## Test and Build Signals
- `subsys_initcall(ssam_core_init)` should register the serdev driver after bus/cache setup.
- Runtime bind should create `/sys/.../sam/firmware_version`, log SAM firmware version, and expose the controller to clients.
- Suspend/resume testing should show D0/display notifications and wake IRQ arming behavior.
- Module unload or driver unbind should remove clients, close serdev, and unregister caches/bus cleanly.
