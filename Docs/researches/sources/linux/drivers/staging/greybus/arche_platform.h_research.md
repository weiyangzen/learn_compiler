# Research: sources/linux/drivers/staging/greybus/arche_platform.h

## Purpose
`arche_platform.h` is the shared internal interface between the Arche platform controller and the Arche APB controller. It standardizes platform states and declares module-local init/exit plus APB operational control functions.

## Important APIs/data structures
- `enum arche_platform_state` defines `OFF`, `ACTIVE`, `STANDBY`, and `FW_FLASHING`.
- Declares `arche_apb_init()` and `arche_apb_exit()` for registering the APB child platform driver.
- Declares APB state operations: `apb_ctrl_coldboot()`, `apb_ctrl_fw_flashing()`, `apb_ctrl_standby_boot()`, and `apb_ctrl_poweroff()`.

## Control flow
`arche-platform.c` calls `arche_apb_init()` during module init after registering the parent driver and calls `arche_apb_exit()` during module exit. Parent code calls APB operations while iterating children; `arche-apb-ctrl.c` implements them by converting `struct device` to `struct platform_device`.

## Dependencies
Requires Linux `struct device` declarations via includers and uses init/exit annotations. It is private to the Arche Greybus platform files in this source subset.

## Integration points
The header is the handoff point for parent/child power-state coordination. It keeps both drivers using the same state enum for sysfs and internal state machines.

## Risks
The state enum is shared but there is no formal validation that parent and child transitions are compatible. The operational functions accept generic `struct device *`, so callers must only pass devices bound to the APB controller.

## Test/build signals
Build success of `arche-platform.c` and `arche-apb-ctrl.c` confirms declarations and definitions match. Runtime state strings in both drivers should remain aligned with this enum.
