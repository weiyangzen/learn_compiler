# Research: sources/linux/drivers/platform/chrome/cros_usbpd_logger.c

## Purpose
This platform driver periodically drains Chrome EC USB Power Delivery log entries and prints decoded events to the kernel log as `PDLOG` lines.

## Important APIs/Data Structures
`struct logger_data` stores the device, parent `struct cros_ec_dev`, reusable EC command buffer, delayed work item, and ordered workqueue. `ec_get_log_entry` sends `EC_CMD_PD_GET_LOG_ENTRY`; `cros_usbpd_print_log_entry` formats known event types such as charger state, accessory RW failure, power-supply fault, DisplayPort mode, and video codec information.

## Control Flow
Probe allocates logger state, creates an ordered workqueue, initializes an autocanceled delayed work item, and queues the first run after `CROS_USBPD_LOG_UPDATE_DELAY`. Each work run reads up to `CROS_USBPD_MAX_LOG_ENTRIES` entries, stopping on command error or `PD_EVENT_NO_ENTRY`, prints each decoded entry with a reconstructed wall-clock timestamp, then requeues itself for the next minute. Suspend cancels the delayed work synchronously; resume queues it again.

## Dependencies
The driver depends on Chrome EC command transport, EC USB-PD log structures, devm workqueue helpers, ktime/RTC conversion, kernel logging, and platform-device MFD parenting.

## Integration Points
The platform device name is `cros-usbpd-logger`, normally created by Chrome EC platform code. It uses the parent EC dev's command offset and EC device pointer, so it shares the same transport as other Chrome EC clients.

## Risks
The EC command buffer is reused by delayed work and assumes serialized execution by the ordered workqueue plus suspend cancellation. Log printing is informational and not exposed through a structured userspace ABI. Unknown event payloads are printed as hex bytes. Long EC error periods produce debug messages but the worker keeps retrying every minute.

## Test/Build Signals
Build with Chrome EC protocol and devm helper support. Test draining multiple entries, no-entry behavior, known event formatting, unknown event hex formatting, suspend/resume cancellation and requeue, EC command failures, and timestamp reconstruction from EC-relative log timestamps.
