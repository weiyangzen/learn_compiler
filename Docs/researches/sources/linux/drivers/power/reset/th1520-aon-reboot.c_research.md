# Research: sources/linux/drivers/power/reset/th1520-aon-reboot.c

## Purpose
Provides T-HEAD TH1520 AON firmware based poweroff and restart handling through the auxiliary-bus firmware interface.

## Important APIs/Data Structures
Important items are `struct th1520_aon_msg_empty_body`, `th1520_aon_pwroff_handler`, `th1520_aon_restart_handler`, `th1520_aon_reboot_probe`, and the auxiliary device ID table.

## Control Flow
The auxiliary probe receives the AON firmware device context and registers managed sys-off handlers for poweroff and restart. The callbacks send firmware messages with empty bodies requesting shutdown or reboot.

## Dependencies
Depends on `TH1520_PM_DOMAINS`, auxiliary bus, the TH1520 AON firmware header, OF/module matching, and sys-off handlers.

## Integration Points
Selected by `POWER_RESET_TH1520_AON`; it is a child of the TH1520 AON firmware infrastructure and plugs firmware-mediated reset into generic kernel paths.

## Risks
Firmware message IDs and response semantics are external ABI. If the AON service is unavailable or rejects a command, poweroff/restart cannot proceed. Auxiliary-device lifetime must outlive registered sys-off handlers, which devm handles.

## Test/Build Signals
Build with TH1520 PM domain/AON support. Tests should bind the auxiliary device, trigger both sys-off modes, and verify firmware calls and error propagation.
