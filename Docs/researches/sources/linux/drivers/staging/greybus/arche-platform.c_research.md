# Research: sources/linux/drivers/staging/greybus/arche-platform.c

## Purpose
`arche-platform.c` controls the Arche SVC side of the platform, coordinates APB child devices, handles wake-detect coldboot signaling, manages the SVC reference clock/reset/sysboot lines, and registers the Arche platform driver.

## Important APIs/data structures
- `struct arche_platform_drvdata` stores SVC GPIOs, reference clock, APB child count, platform state, wake-detect IRQ state, locks, PM notifier, and device pointer.
- `enum svc_wakedetect_state` models wake-detect edge sequencing from idle through coldboot trigger/start.
- Uses `arche_platform_state` from `arche_platform.h` for shared SVC/APB state names.
- Registers a `state` sysfs attribute with `off`, `active`, `standby`, and `fw_flashing` handling.

## Control flow
Probe requests SVC reset/sysboot/refclk/wake GPIOs and clock, registers a threaded wake-detect IRQ, creates sysfs state, populates child APB nodes, registers a PM notifier, and coldboots unless `arche,init-off` is set. Wake-detect IRQ logic measures low pulse duration; a long pulse schedules the threaded handler, which powers APBs off, coldboots children, enables hub mode, and returns to idle. Sysfs and PM paths serialize state transitions with `platform_state_mutex`.

## Dependencies
Depends on GPIO, clocks, platform/of population, interrupts, suspend notifier, Greybus headers, and optional `usb3613_hub_mode_ctrl()` when `CONFIG_USB_HSIC_USB3613` is enabled. It calls APB control functions declared in `arche_platform.h`.

## Integration points
The driver matches `"google,arche-platform"` and creates APB child devices via `of_platform_populate()`. It initializes and exits the APB controller driver in the same module. It controls USB3613 hub mode around APB power transitions.

## Risks
Standby state is exposed but not implemented. Suspend/resume platform PM callbacks are placeholders, while the PM notifier performs actual power cycling. Wake-detect state changes are split between hard IRQ, threaded IRQ, and sysfs/PM paths, so lock discipline is critical. Child APB failures are logged but `device_for_each_child()` callbacks intentionally return zero, allowing partial failures.

## Test/build signals
Build signals are `gb-arche.o` containing both platform and APB controller objects. Runtime signals include `state` sysfs, wake-detect IRQ activity, APB child population, PM notifier behavior, and SVC/APB coldboot logs.
