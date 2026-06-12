# Research: sources/linux/drivers/platform/chrome/cros_ec_debugfs.c

## Purpose
This file exposes ChromeOS EC debugging information through debugfs, including console logs, USB-PD port status, EC uptime, panic info, resume result, and suspend timeout tuning.

## Important APIs/Data Structures
`struct cros_ec_debugfs` stores the EC child device, debugfs directory, circular console log buffer, preallocated console-read command, delayed poll work, panicinfo blob, and panic notifier. File operations implement `console_log`, `pdinfo`, and `uptime` reads. `log_poll_period_ms` is a module parameter.

## Control Flow
Probe creates a debugfs directory named after the EC, fetches panic info if present, creates console-log support if EC console-read version 1 is supported, creates PD/uptime/resume/suspend files, and registers a panic notifier. Console log work snapshots and drains recent EC logs into a circular buffer on a recurring delayed-work schedule. Readers block or poll on the circular buffer. Panic events force an immediate log poll and flush.

## Dependencies
The driver depends on debugfs, delayed work, circular buffers, waitqueues, Chrome EC command/protocol helpers, platform child data, and PM hooks.

## Integration Points
It binds to platform id `cros-ec-debugfs` under `cros-ec-dev`. It consumes EC commands such as `EC_CMD_CONSOLE_READ`, `EC_CMD_USB_PD_CONTROL`, `EC_CMD_GET_UPTIME_INFO`, and `EC_CMD_GET_PANIC_INFO`.

## Risks
Console log data can be dropped when the fixed circular buffer fills. Debugfs is not a stable ABI, but it exposes operational knobs such as `suspend_timeout_ms`. The remove path removes debugfs before canceling console work, so correctness depends on work cleanup preventing stale access after teardown.

## Test/Build Signals
Build is controlled by `CONFIG_CROS_EC_DEBUGFS` and `DEBUG_FS`. Runtime signals include debugfs file creation, readable console logs, PD status output, uptime support detection, panicinfo blob creation, and suspend/resume cancellation/rescheduling of log polling.
