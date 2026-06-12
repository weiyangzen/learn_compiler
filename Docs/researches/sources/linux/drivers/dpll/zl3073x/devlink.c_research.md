# Research: sources/linux/drivers/dpll/zl3073x/devlink.c

## Purpose
This file integrates the ZL3073x driver with Linux devlink. It owns devlink allocation, info reporting, reload handling, a configurable `clock_id` parameter, and the firmware flashing workflow that coordinates `fw.c`, `flash.c`, and core runtime stop/start.

## Important APIs/Data Structures
Important entry points are `zl3073x_devm_alloc()`, `zl3073x_devlink_register()`, and `zl3073x_devlink_flash_notify()`. Internal devlink callbacks include `zl3073x_devlink_info_get()`, `zl3073x_devlink_reload_down()`, `zl3073x_devlink_reload_up()`, and `zl3073x_devlink_flash_update()`. The file also defines the devlink ops table and a `CLOCK_ID` devlink parameter validator.

## Control Flow
Allocation starts with `devlink_alloc()`, then `zl3073x_devm_alloc()` stores the private `zl3073x_dev` and registers a devres cleanup action. Registration in `zl3073x_devlink_register()` installs parameters, seeds driverinit `clock_id`, registers the devlink instance, and adds automatic unregister cleanup. Flash update flow loads firmware text into parsed components, stops normal runtime, enters flash mode, flashes each component, exits flash mode, restarts normal runtime, and reports progress or failure through devlink status notifications.

## Dependencies
This file depends on the core read helpers in `core.c`, on `dpll.h` for runtime restart side effects, on `flash.[ch]` and `fw.[ch]` for firmware update implementation, and on `regs.h` for ID/version register definitions. It uses the kernel devlink subsystem heavily.

## Integration Points
Transport probe files call `zl3073x_devm_alloc()`. `core.c` calls `zl3073x_devlink_register()` after DPLL initialization. `flash.c` uses `zl3073x_devlink_flash_notify()` to surface progress. Devlink reload adjusts `zldev->clock_id`, which affects DPLL object identity seen by the rest of the subsystem.

## Risks
Flash-mode transitions are the main risk: a failure between stop, flash-mode entry, programming, and restart can strand the device until the recovery path succeeds. Reload behavior also changes `clock_id`, which alters DPLL object identity and therefore external userspace expectations. The code deliberately tolerates some restart failures only with warnings.

## Test/Build Signals
Expected signals include working `devlink info`, successful devlink parameter validation for non-zero `clock_id`, clean driver reinit reloads, and progress notifications during flash update. Compile-time linkage is also meaningful because many core and flash helpers are referenced here.
