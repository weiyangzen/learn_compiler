# Research: sources/linux/drivers/power/reset/at91-poweroff.c

## Purpose
Implements legacy AT91 shutdown-controller poweroff support, including wake-source reporting and wake-up mode configuration for earlier Atmel/Microchip SoCs.

## Important APIs/Data Structures
Important items are `enum wakeup_type`, the global `struct shdwc`, wakeup mode strings, `at91_wakeup_status`, `at91_poweroff`, `at91_poweroff_get_wakeup_mode`, `at91_poweroff_dt_set_wakeup_mode`, and the `at91_poweroff_driver`.

## Control Flow
Probe maps shutdown-controller registers, enables the slow clock, logs wakeup status, configures wakeup inputs from device-tree properties, and installs `pm_power_off = at91_poweroff`. The poweroff path writes the keyed shutdown command and spins. Remove clears the global poweroff hook if it still owns it and disables the clock.

## Dependencies
Depends on AT91 architecture support, OF address mapping, clocks, shutdown-controller register definitions, and AT91 DDR low-power constants.

## Integration Points
Selected by `POWER_RESET_AT91_POWEROFF`, it integrates with the global `pm_power_off` hook and the platform-driver model. Device-tree properties define wakeup modes and debounce behavior.

## Risks
The driver uses singleton global state because `pm_power_off` is global. Register programming is SoC-specific; a wrong compatible or wakeup mode can prevent shutdown or wakeup. Direct `pm_power_off` ownership can conflict with newer sys-off handlers if both are enabled.

## Test/Build Signals
Build under `ARCH_AT91`. Runtime tests should inspect wake-source logs, verify wakeup mode DT parsing, run suspend/poweroff on supported SoCs, and remove the module only when it owns `pm_power_off`.
