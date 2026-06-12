# Research: sources/linux/drivers/input/keyboard/imx-sm-bbm-key.c

## Purpose
SCMI i.MX System Manager BBM power-key driver. It receives BBM button notifications through the i.MX SCMI protocol and reports a configurable Linux key, defaulting to `KEY_POWER`.

## Important APIs and Data Structures
`struct scmi_imx_bbm` stores the SCMI protocol handle, BBM protocol ops, notifier, keycode, current state, suspend flag, delayed work, and input device. The main external API is `button_get()` from `scmi_imx_bbm_proto_ops`, plus SCMI event notifier registration for `SCMI_EVENT_IMX_BBM_BUTTON`.

## Control Flow
`scmi_imx_bbm_key_probe()` obtains the SCMI BBM protocol and initializes wakeup. `scmi_imx_bbm_pwrkey_init()` reads `linux,code`, allocates the input device, installs cleanup, registers the BBM event notifier, and registers input. Notifications call `scmi_imx_bbm_pwrkey_event()`, which wakes the parent and schedules debounce work. The delayed worker reads button state, emits changed key state, relaxes wake locks on release, and reschedules while pressed.

## Dependencies
Depends on SCMI core, i.MX BBM SCMI protocol headers, delayed work, wakeup PM helpers, and input core.

## Integration Points
Registers as an `scmi_driver` for protocol `SCMI_PROTOCOL_IMX_BBM` with name `scmi-imx-bbm-key`. Firmware properties provide `linux,code`.

## Risks
Notification registration errors are logged but not immediately returned before input registration. State is sampled after notifications, so firmware `button_get()` errors can drop transitions. Suspend path force-reports a press on the next event to avoid missed wake presses.

## Test and Build Signals
Build requires the SCMI i.MX BBM protocol. Runtime signals include notifier registration, input device registration, wakeup behavior, press/release events after debounce, and repeated polling while held.
