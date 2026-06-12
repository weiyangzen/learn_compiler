# Research: sources/linux/drivers/input/misc/rave-sp-pwrbutton.c

## Purpose
Power-button input driver for RAVE SP controllers. It translates RAVE SP event notifications into `KEY_POWER` input events.

## Important APIs/Data Structures
`struct rave_sp_power_button` contains the input device and notifier block. The event code of interest is `RAVE_SP_EVNT_BUTTON_PRESS`. It uses `rave_sp_action_unpack_event()`, `rave_sp_action_unpack_value()`, and `devm_rave_sp_register_event_notifier()`.

## Control Flow
Probe allocates and registers an input device named after the platform device, enables `KEY_POWER`, then registers a high-priority notifier. The notifier unpacks each RAVE SP action; matching button events report the unpacked value as `KEY_POWER` state, sync input, and stop notifier propagation.

## Dependencies
Depends on the RAVE SP MFD/event subsystem, platform/OF matching (`zii,rave-sp-pwrbutton`), and input core.

## Integration Points
The driver is an MFD child of the RAVE SP controller and relies on its event-notifier bus. It exposes power-button state to userspace through evdev.

## Risks
The driver trusts the value field to be a valid key state. If notifier priority conflicts with other RAVE SP consumers, `NOTIFY_STOP` may prevent later observers from seeing power-button events.

## Test/Build Signals
Build signal is the OF/platform driver with RAVE SP headers. Runtime checks are notifier registration, RAVE SP press/release events producing evdev `KEY_POWER`, and no events for unrelated action IDs.
