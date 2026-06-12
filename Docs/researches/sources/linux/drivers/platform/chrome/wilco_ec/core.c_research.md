# Research: sources/linux/drivers/platform/chrome/wilco_ec/core.c

## Purpose
This is the entry-point platform driver for the ChromeOS Wilco Embedded Controller. It reserves ACPI-provided I/O regions, initializes MEC mailbox access, sets up core EC state, and creates child platform devices for Wilco EC feature drivers.

## Important APIs/Data Structures
The driver owns `struct wilco_ec_device`, initialized with `dev`, `mailbox_lock`, data buffer, I/O resources, and child platform-device pointers. `wilco_get_resource` wraps `platform_get_resource` and `devm_request_region` for the Host Data, Host Command, and MEC EMI regions.

## Control Flow
Probe allocates EC state, initializes the mailbox mutex and shared data buffer, reserves three I/O resources, and calls `cros_ec_lpc_mec_init` with the packet region. It then registers child devices for debugfs, RTC, charger, and telemetry, initializes keyboard LEDs, and creates sysfs attributes. Error paths unwind child devices and sysfs in reverse order.

Remove unregisters telemetry and charger children, removes sysfs, unregisters RTC, and unregisters debugfs if present.

## Dependencies
The file depends on ACPI platform matching, I/O port resources, `cros_ec_lpc_mec` low-level access, Wilco EC platform data definitions, keyboard LED initialization, and sysfs helper functions from the same module.

## Integration Points
It binds to ACPI `GOOG000C` or platform ID `wilco-ec`. Child devices named `wilco-ec-debugfs`, `rtc-wilco-ec`, `wilco-charger`, and `wilco_telem` are consumed by other Wilco or platform drivers. The shared mailbox state is used by `mailbox.c`, sysfs, properties, LEDs, telemetry, and debugfs.

## Risks
The debugfs child registration failure is ignored, so absence of debugfs is nonfatal. Other child registration failures abort probe. All mailbox users depend on the shared data buffer and mailbox mutex initialized here. Telemetry is passed platform data copied from the EC object, so consumers must be careful about which fields are value-copied versus pointer-backed.

## Test/Build Signals
Build with `CONFIG_WILCO_EC`. Test ACPI binding, missing I/O resources, region request conflicts, child-device registration failures, sysfs add/remove, keyboard LED initialization failure, and clean remove after partial probe failures.
