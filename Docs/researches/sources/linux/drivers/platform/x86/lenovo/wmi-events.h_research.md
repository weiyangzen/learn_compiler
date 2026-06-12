# Research: sources/linux/drivers/platform/x86/lenovo/wmi-events.h

## Purpose
This header declares the public notifier interface for Lenovo WMI event consumers.

## Important APIs/Data Structures
`enum lwmi_events_type` currently defines `LWMI_EVENT_THERMAL_MODE = 1`. The header declares register, unregister, and device-managed notifier registration functions.

## Control Flow
There is no implementation control flow in the header. Consumers install a `struct notifier_block` whose callback receives an event command and event-specific data.

## Dependencies
It uses forward declarations for `struct device` and `struct notifier_block`, keeping consumers independent of the WMI implementation details.

## Integration Points
`wmi-events.c` implements these functions and exports them in namespace `LENOVO_WMI_EVENTS`. `wmi-gamezone.c` consumes the devm registration helper.

## Risks
The data payload type is implicit: thermal-mode callbacks receive a pointer to a thermal-mode value. Consumers must match the command before interpreting `void *data`.

## Test/Build Signals
Build signals are correct prototypes for notifier consumers and namespace imports. Runtime tests are covered through event dispatch in `wmi-events.c`.
