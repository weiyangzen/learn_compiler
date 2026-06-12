# Research: sources/linux/drivers/input/apm-power.c

## Purpose
This file implements a small input handler that bridges input power events to APM emulation suspend requests. It is intended for systems where a suspend key should request suspend without userspace policy handling.

## Important APIs/Data Structures
The main functions are `system_power_event()`, `apmpower_event()`, `apmpower_connect()`, `apmpower_disconnect()`, `apmpower_init()`, and `apmpower_exit()`.

`apmpower_ids` matches input devices that advertise `EV_PWR`. `apmpower_handler` registers the input handler with event, connect, disconnect, name, and ID-table callbacks. The action path uses `apm_queue_event(APM_USER_SUSPEND)` for `KEY_SUSPEND`.

## Control Flow
Module initialization registers `apmpower_handler` with the input core. When a matching input device appears, `apmpower_connect()` allocates an `input_handle`, registers it, and opens the device. For key-down events only (`value == 1`), `apmpower_event()` filters `EV_PWR` events and passes the code to `system_power_event()`. Only `KEY_SUSPEND` queues an APM user suspend event and logs the request. Disconnect closes the device, unregisters the handle, and frees it.

## Dependencies
The file depends on the input core, module/init helpers, slab allocation, PM/APM emulation, and key/event definitions. Its Kconfig symbol depends on `INPUT && APM_EMULATION`.

## Integration Points
It integrates with the input handler framework through `input_register_handler()` and `input_unregister_handler()`. It integrates with APM emulation through `apm_queue_event()`. The Makefile builds it as `apm-power.o` when `CONFIG_INPUT_APMPOWER` is enabled.

## Risks
The handler intentionally ignores key release and repeat-like values, so only exact key-down value `1` triggers suspend. It matches all devices with `EV_PWR`, so any such device reporting `KEY_SUSPEND` can request suspend. Error handling during connect must keep handle registration and allocation balanced.

## Test/Build Signals
Build requires `CONFIG_INPUT_APMPOWER` and `CONFIG_APM_EMULATION`. Runtime signals include successful handler registration, matching an `EV_PWR` input device, a suspend key-down event, the "Requesting system suspend..." log line, and an APM user suspend event being queued.
