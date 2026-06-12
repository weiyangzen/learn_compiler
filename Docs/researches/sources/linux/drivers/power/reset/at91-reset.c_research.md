# Research: sources/linux/drivers/power/reset/at91-reset.c

## Purpose
Implements AT91 reset-controller restart support, reset-reason reporting, and optional device reset-controller operations for newer SoCs.

## Important APIs/Data Structures
Core structures are `struct at91_reset`, `struct at91_reset_data`, and `enum reset_type`. Key functions include `at91_reset`, `at91_reset_reason`, `power_on_reason_show`, reset-controller callbacks `at91_reset_assert`, `at91_reset_deassert`, `at91_reset_dev_status`, `at91_reset_of_xlate`, `at91_rcdev_init`, and `at91_reset_probe`.

## Control Flow
Probe maps the RSTC, optionally maps RAM controllers so restart can place SDRAM in low power before reset, loads SoC-specific reset arguments, enables the slow clock, optionally registers a reset controller, adjusts SAM9X60 user-reset mode, registers a restart notifier, and creates a `power_on_reason` sysfs file. Restart executes an inline assembly sequence that powers down SDRAM and writes the keyed reset command.

## Dependencies
Depends on AT91 clock, I/O mapping, reset-controller framework, restart notifiers, power-on-reason string constants, OF match data, and AT91 SDRAM/DDR register definitions.

## Integration Points
Built by `POWER_RESET_AT91_RESET`; it participates in the generic restart path and can expose reset controls through device-tree reset specifiers for SoCs with `n_device_reset`. The sysfs attribute integrates with platform diagnostics.

## Risks
The restart path is highly hardware-specific assembly and assumes mapped RAM controller registers remain usable. Probe creates `power_on_reason` after registering restart; an attribute creation failure returns without unregistering the restart handler in the visible code path. Device reset IDs are range-limited and must match binding constants.

## Test/Build Signals
Build on `ARCH_AT91` with reset-controller support. Tests should cover restart on each compatible, reset-reason decoding, sysfs attribute creation/removal, SAM9X60 mode updates, and assert/deassert/status operations for SAMA7G5 reset IDs.
