# Research: sources/linux/drivers/ata/libata-zpodd.c

## Purpose
`libata-zpodd.c` implements ZPODD support for ATAPI optical drives that can enter a zero-power state under ACPI control. It detects whether an optical drive supports the required mechanism, tracks whether the drive has remained “zero power ready” long enough to power off, enables ACPI runtime wake, and restores device-visible state after wakeup.

## Important APIs/Data Structures
- `struct zpodd`: per-device state tracking mechanism type, wake-notify origin, sampled readiness, readiness timestamp, and whether the drive was powered off during suspend.
- `zpodd_init()` / `zpodd_exit()`: attach and remove the per-device ZPODD state.
- Power-management helpers: `zpodd_on_suspend()`, `zpodd_zpready()`, `zpodd_enable_run_wake()`, `zpodd_disable_run_wake()`, `zpodd_post_poweron()`.
- Detection helpers: `zpodd_get_mech_type()`, `zpready()`, and `eject_tray()`.
- ACPI notification hooks: `zpodd_wake_dev()`, `ata_acpi_add_pm_notifier()`, `ata_acpi_remove_pm_notifier()`.
- Module parameter `zpodd_poweroff_delay` controls how long a ready state must persist before the drive is considered eligible for zero-power suspend.

## Control Flow
- `zpodd_init()` runs only for devices with an ACPI companion that supports power-off. It probes the removable-medium feature descriptor with `GET CONFIGURATION`, accepts only slot or drawer mechanisms, allocates `struct zpodd`, installs an ACPI notify handler, and exposes PM QoS flags.
- During suspend evaluation, `zpodd_on_suspend()` samples `zpready()`. The first ready observation records a timestamp; only if readiness persists for `zpodd_poweroff_delay` seconds does `zp_ready` become true.
- When the system decides to power off the drive, `zpodd_enable_run_wake()` disables disk events, marks the device powered off, and enables ACPI device wake on the transport device.
- ACPI wake notifications arrive through `zpodd_wake_dev()`. If the SCSI generic device is runtime-suspended, the handler records `from_notify` and triggers runtime resume.
- After libata recovers the device, `zpodd_post_poweron()` clears the powered-off state, optionally ejects the tray for drawer-type drives woken by user action, resets readiness sampling state, and re-enables disk events.
- `zpodd_exit()` removes the ACPI notify handler and frees the per-device state.

## Dependencies
- Depends on ATAPI internal command execution through `ata_exec_internal()`, `atapi_eh_tur()`, and `atapi_eh_request_sense()`.
- Uses ACPI and PM-runtime infrastructure, SCSI disk-event helpers, PM QoS exposure, and the ATA transport device embedded in `struct ata_device`.
- Feature detection relies on CD/DVD packet command definitions from `<linux/cdrom.h>`.

## Integration Points
- The per-device pointer `dev->zpodd` is declared and gated in `libata.h`, allowing the rest of libata to test whether ZPODD is enabled for a device.
- Runtime suspend/resume and EH recovery paths elsewhere in libata call `zpodd_on_suspend()`, `zpodd_enable_run_wake()`, `zpodd_disable_run_wake()`, and `zpodd_post_poweron()` to integrate optical zero-power behavior with normal port power management.
- ACPI binding comes through the transport object created by `libata-transport.c`, and disk event suppression targets the `scsi_device` configured by `libata-scsi.c`.

## Risks
- Readiness detection depends on very specific sense-key/ASC/ASCQ combinations. Drives with nonstandard sense behavior may never qualify for zero-power or may be misclassified.
- ACPI notify handling assumes the `scsi_device` generic device is the correct runtime PM target; ordering or lifetime issues around resume and detach could be fragile.
- Drawer-type drives wake-triggered by user eject requests need the tray-eject command only after link/device recovery. Calling it too early would fail silently or destabilize resume.
- The state machine is PM-core synchronized rather than explicitly locked; future callers must preserve those serialization assumptions.

## Test/Build Signals
- Build signals include `CONFIG_SATA_ZPODD` gating and successful linkage against ACPI, PM runtime, and ATAPI helper symbols.
- Runtime validation should cover probe-time mechanism detection, readiness sampling over time, ACPI wake-triggered resume, tray eject for drawer drives, and disk-event suppression/re-enable around power-off and power-on.
- Negative tests are important: unsupported mechanisms, missing ACPI power-off capability, failed `GET CONFIGURATION`, and unexpected sense data should all leave `dev->zpodd` unset without affecting normal ATAPI operation.
