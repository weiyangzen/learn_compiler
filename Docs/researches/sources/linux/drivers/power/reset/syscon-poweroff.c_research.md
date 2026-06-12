# Research: sources/linux/drivers/power/reset/syscon-poweroff.c

## Purpose
Implements a generic syscon/regmap poweroff driver controlled by device-tree supplied offset, mask, and value properties.

## Important APIs/Data Structures
`struct syscon_poweroff_data` stores the regmap, offset, mask, value, and optional timeout. Key functions are `syscon_poweroff`, `syscon_poweroff_probe`, and the built-in `syscon_poweroff_driver`.

## Control Flow
Probe obtains a syscon regmap, reads DT properties such as `offset`, `mask`, and `value`, fills defaults, and registers a managed `SYS_OFF_MODE_POWER_OFF` handler. The handler updates the syscon register and delays if requested.

## Dependencies
Depends on OF, syscon/regmap, MMIO availability, platform devices, delays, and sys-off poweroff.

## Integration Points
Selected by `POWER_RESET_SYSCON_POWEROFF`; it lets board DTs describe simple register-driven poweroff without a custom driver.

## Risks
Generic DT-provided offsets and masks are powerful but risky: a bad value can write unrelated system-control registers. Poweroff success depends entirely on external hardware interpreting the register update.

## Test/Build Signals
Build with OF, HAS_IOMEM, and MFD_SYSCON. Tests should cover required/missing DT properties, mask/value update behavior, and board-level poweroff.
