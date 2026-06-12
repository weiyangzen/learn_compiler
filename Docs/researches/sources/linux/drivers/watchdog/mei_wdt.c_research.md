# Research: sources/linux/drivers/watchdog/mei_wdt.c

## Purpose
Intel MEI iAMT watchdog driver. It communicates with Intel Management Engine firmware over a MEI client, dynamically registering a watchdog device only when firmware says the watchdog is required.

## Important APIs/data structures
- `struct mei_wdt` stores MEI client device, watchdog_device, state machine, timeout, response completion, registration mutex, unregister work, and optional debugfs dentry.
- `enum mei_wdt_state` tracks probe, idle, start, running, stopping, and not-required states.
- Management-control request/response structs encode start/ping and stop messages.
- `wd_ops` implements watchdog start, stop, ping, and set_timeout.

## Control flow
Probe allocates state, enables the MEI client, registers RX and notification callbacks, records firmware version, then either pings firmware to learn whether registration is needed or registers immediately for legacy clients. Watchdog start only transitions state to START; the actual firmware start occurs on ping. Ping sends `START_WD_TIMER_REQ`, optionally waits for a response, and marks running. Stop sends `STOP_WD_TIMER_REQ` only from RUNNING. RX validates management-control responses, registers or unregisters the watchdog based on `WDSTATE_NOT_REQUIRED`, and completes pending pings. Notification can re-register after firmware later requires the watchdog. Remove completes waiters, cancels unregister work, unregisters watchdog, disables MEI, removes debugfs, and frees state.

## Dependencies
Depends on MEI client bus APIs, firmware protocol UUID/version, watchdog core, completions, mutexes, workqueue, debugfs when enabled, and packed management-control messages.

## Integration points
Binds to MEI UUID `05B79A6F-4628-4D7F-899D-A91514CB32AB`. Exposes watchdog identity `iamt_wdt` with alarm-only option. Debugfs can report activation and state. Firmware notifications can change watchdog registration at runtime.

## Risks
State transitions are asynchronous and depend on firmware responses; deadlocks are avoided by doing unregister in workqueue context. Ping waits can be interrupted. Firmware can declare the watchdog not required, causing userspace device removal. Global `wd_info.firmware_version` is mutable per client instance.

## Test/build signals
Build with MEI and watchdog support, plus optional debugfs. Runtime tests should cover MEI client enable, probe-time firmware response, watchdog registration/unregistration, ping response completion, stop command, notification reactivation, and remove while a ping is pending.
