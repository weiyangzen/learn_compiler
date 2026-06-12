# Research: sources/linux/drivers/tty/serial/serial_ctrl.c

## Purpose
`serial_ctrl.c` implements the internal serial-base controller driver. It binds to serial-base `"ctrl"` devices, enables runtime PM on them, and provides thin controller-level registration wrappers around serial core port registration.

## Important APIs/Data Structures
- Static `device_driver serial_ctrl_driver` named `"ctrl"` with suppressed bind attributes.
- `serial_ctrl_probe()` and `serial_ctrl_remove()` enable/disable runtime PM.
- `serial_ctrl_register_port()` calls `serial_core_register_port()`.
- `serial_ctrl_unregister_port()` calls `serial_core_unregister_port()`.
- `serial_base_ctrl_init()`/`serial_base_ctrl_exit()` register/unregister the controller driver on the serial-base bus.

## Control Flow
- `serial_base_bus.c` calls `serial_base_ctrl_init()` during serial-base bus init.
- When a serial-base controller device is added, the bus match function binds it to this driver and probe enables runtime PM.
- Public port add/remove from `serial_port.c` route through this file before reaching `serial_core.c`.
- Driver exit unregisters the internal controller driver.

## Dependencies
- Uses device core, module, PM runtime, serial core declarations, spinlock include, and `serial_base.h`.
- Depends on `serial_base_driver_register()` to attach to the private serial-base bus.

## Integration Points
- Sits between `serial_port.c` public wrappers and `serial_core.c` real registration.
- Binds controller devices allocated in `serial_base_bus.c`.
- Runtime PM state on controller devices can be used by future controller-level behavior even though this file currently only enables it.

## Risks
- This is intentionally thin; any future controller behavior must avoid duplicating port-level PM logic in `serial_port.c`.
- If controller probe fails in future changes, serial core registration paths would need to account for bind failures.
- Suppressed bind attrs mean users cannot manually bind/unbind this internal driver, which is intended but limits debugging through sysfs.

## Test/Build Signals
- Build serial-base support and confirm the `"ctrl"` driver registers during arch init.
- Runtime signal is automatic binding of serial-base controller devices with runtime PM enabled.
