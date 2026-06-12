# Research: sources/linux/drivers/power/reset/syscon-reboot.c

## Purpose
Implements a generic syscon/regmap restart driver with optional reboot-mode bit handling for specific SoCs.

## Important APIs/Data Structures
Important structures are `struct reboot_mode_bits`, `struct reboot_data`, and `struct syscon_reboot_context`. Main functions are `syscon_restart_handle` and `syscon_reboot_probe`, with compatible-specific data such as `gs101_reboot_data`.

## Control Flow
Probe obtains the syscon regmap, reads offset/mask/value properties or match data, stores optional mode bits, and registers a restart notifier. The restart handler optionally derives mode bits from the reboot command and writes the configured syscon reset value.

## Dependencies
Depends on OF, syscon/regmap, reboot notifiers, delays, platform devices, and MMIO-capable syscon providers.

## Integration Points
Selected by `POWER_RESET_SYSCON`; it is the generic register-driven reboot provider for many DT-described boards and SoCs.

## Risks
Generic register writes can be hazardous if DT offsets or masks are wrong. Mode-bit parsing is SoC-specific and must match firmware expectations. If the syscon write does not reset the machine, reboot falls through after the handler.

## Test/Build Signals
Build with OF, HAS_IOMEM, and MFD_SYSCON. Tests should cover plain reset properties, compatible match data, reboot commands that set mode bits, and actual reboot behavior.
