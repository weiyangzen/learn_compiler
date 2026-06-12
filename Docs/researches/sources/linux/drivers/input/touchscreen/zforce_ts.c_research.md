# Research: sources/linux/drivers/input/touchscreen/zforce_ts.c

## Purpose
This file implements the Neonode zForce I2C touchscreen driver. It speaks the controller's framed command/notification protocol, configures resolution and scan frequency, reports two direct multitouch contacts, and supports wakeup-aware suspend/resume.

## Important APIs/Data Structures
- `struct zforce_point` stores decoded contact coordinates, state, id, area, orientation, pressure, and probability.
- `struct zforce_ts` stores I2C/input state, reset and interrupt GPIOs, suspend flags, firmware version fields, and command completion state.
- `zforce_send_wait()` sends framed commands and waits for matching responses.
- `zforce_start()` initializes the controller, sets resolution, scan frequency, dual-touch config, and data request mode.
- `zforce_read_packet()` validates frame start/length and reads payloads.
- `zforce_irq_thread()` dispatches touch notifications, boot complete notifications, command responses, status responses, and invalid-command notifications.

## Control Flow
Probe gets reset/IRQ GPIOs, enables the `vdd` regulator, allocates input, parses legacy and generic touchscreen size properties, initializes two MT slots, requests a threaded IRQ, releases reset, waits for boot completion, queries status, stops the device, marks it wakeup-capable, and registers input. Input open starts streaming; close deactivates the controller. IRQ handling drains packets while the level interrupt GPIO remains active.

## Dependencies
The driver depends on I2C, GPIO descriptors, a `vdd` regulator, threaded IRQs, input MT, touchscreen property parsing, PM wakeup helpers, and optional OF matching for `neonode,zforce`.

## Integration Points
It binds to I2C id `zforce-ts` and OF compatible `neonode,zforce`. It accepts legacy `x-size`/`y-size` plus standard touchscreen properties, uses reset and IRQ GPIOs, and integrates with system wakeup through `device_set_wakeup_capable()` and `enable_irq_wake()`.

## Risks
Command completion relies on response IDs matching `command_waiting`; unexpected packets can leave waits timing out. The IRQ loop calls `gpiod_get_value_cansleep(ts->gpio_int)`, so the interrupt GPIO is part of normal draining, not just optional metadata. Contact ids are one-based and converted to slots by subtracting one; invalid ids would threaten slot bounds.

## Test/Build Signals
Build with I2C, GPIO, regulator, input MT, and PM. Runtime signals include boot-complete notification, successful initialize/status/deactivate command sequence at probe, touch frames with two slots, and suspend/resume behavior for both wakeup and non-wakeup configurations.
