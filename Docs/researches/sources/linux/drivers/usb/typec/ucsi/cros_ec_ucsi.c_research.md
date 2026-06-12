# Research: sources/linux/drivers/usb/typec/ucsi/cros_ec_ucsi.c

## Purpose
This file implements a UCSI transport driver for ChromeOS EC firmware that exposes a UCSI Platform Policy Manager. It translates UCSI register reads and control writes into ChromeOS EC commands and receives UCSI notifications through the ChromeOS USB-PD notifier chain.

## Important APIs and Data Structures
`struct cros_ucsi_data` stores the device, UCSI core instance, EC pointer, notifier block, notification work, delayed write-timeout recovery work, timeout counter, completion, and flags. EC access is implemented by `cros_ucsi_read()` using `EC_CMD_UCSI_PPM_GET` and `cros_ucsi_async_control()` using `EC_CMD_UCSI_PPM_SET`.

The `cros_ucsi_ops` table supplies UCSI core operations: version, CCI, message-in reads, polling via the same CCI read, async control, sync control through a wrapper, and optional partner-altmode mode-selection hooks.

## Control Flow
Probe finds the parent ChromeOS EC device, allocates state, initializes work items, creates a UCSI core instance, attaches driver data, registers for ChromeOS USB-PD notifications, and calls `ucsi_register()`. Notifier events drive two paths: `PD_EVENT_INIT` calls `ucsi_resume()` to re-enable UCSI after EC initialization, while `PD_EVENT_PPM` schedules work to read CCI and call `ucsi_notify_common()`.

Control writes use `ucsi_sync_control_common()`. If a write times out or hits a busy PPM, delayed recovery checks CCI. If the EC remains busy, it retries up to `WRITE_TMO_CTR_MAX`; if a command completed after timeout, it sends an async ACK; otherwise it treats recovery like resume.

## Dependencies
The file depends on ChromeOS EC protocol headers, `cros_ec_cmd()`, `cros_usbpd_register_notify()`, the platform bus, ACPI/OF matching, workqueues, completions, and the UCSI core API.

## Integration Points
It registers as a platform driver with platform ID `KBUILD_MODNAME`, ACPI ID `GOOG0021`, and OF compatible `google,cros-ec-ucsi`. Partner alternate-mode callbacks integrate with Type-C mode-selection helpers when firmware leaves mode control to the OS.

## Risks
EC command size is capped at `MAX_EC_DATA_SIZE`, so UCSI version-dependent payload growth must remain within that limit. Timeout recovery is stateful and can mask late completions only if CCI and ACK handling stay correct. Parent EC discovery differs depending on firmware node presence, which is a probe-time compatibility risk.

## Test and Build Signals
Build requires `CONFIG_CROS_EC_UCSI`, ChromeOS EC MFD support, and USB-PD notifier support. Runtime signals include successful platform probe, UCSI core registration, notifier-driven connector changes, recovery logs after write timeouts, and correct resume behavior on ChromeOS EC LPC systems where EC communication resumes late.
