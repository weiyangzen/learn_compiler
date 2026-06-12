# Research: sources/linux/drivers/power/reset/arm-versatile-reboot.c

## Purpose
Implements restart support for ARM Versatile, RealView, and Versatile Express style syscon reset controllers by writing platform-specific reset values through regmap.

## Important APIs/Data Structures
Important items are `enum versatile_reboot`, `versatile_reboot_of_match`, the global `syscon_regmap` and `versatile_reboot_type`, `versatile_reboot`, `versatile_reboot_nb`, and `versatile_reboot_probe` registered with `device_initcall`.

## Control Flow
Init scans for a matching syscon node, stores the matched reboot type, obtains a syscon regmap by node, and registers a restart notifier. On restart, the handler selects the proper register/value sequence for the matched board and writes through regmap before returning `NOTIFY_DONE`.

## Dependencies
Depends on OF matching, syscon/regmap, the restart notifier framework, and ARM platform reset register definitions encoded in this file.

## Integration Points
Integrates as a built-in early platform restart provider selected by `POWER_RESET_VERSATILE`. The restart notifier participates in the generic kernel reboot path.

## Risks
The file uses global state and supports only one matched syscon. Incorrect compatible data or register offsets can turn reboot into a no-op. Because it is initcall-based rather than a normal driver, missing or late device-tree nodes affect registration.

## Test/Build Signals
Build with `CONFIG_POWER_RESET_VERSATILE`, `OF`, and `MFD_SYSCON`. Runtime tests should reboot each supported board compatible and verify that `register_restart_handler` succeeds and the expected syscon register changes occur.
