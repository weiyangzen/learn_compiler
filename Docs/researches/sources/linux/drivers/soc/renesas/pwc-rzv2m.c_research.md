# Research: sources/linux/drivers/soc/renesas/pwc-rzv2m.c

## Purpose
Implements the Renesas RZ/V2M Power Controller driver, exposing two write-only PWC GPIO outputs and optionally registering a system power-off handler.

## Important APIs/Data Structures
- `struct rzv2m_pwc_priv` stores MMIO base, device pointer, `gpio_chip`, and a cached two-bit output bitmap.
- GPIO operations are `rzv2m_pwc_gpio_get()`, `rzv2m_pwc_gpio_set()`, and `rzv2m_pwc_gpio_direction_output()`.
- `rzv2m_pwc_poweroff()` writes PWC reset, clock-enable, and power-off registers.
- `rzv2m_pwc_gc` defines a two-line, output-only, non-sleeping GPIO chip.

## Control Flow
Probe allocates state, maps the PWC MMIO resource, initializes the write-only GPIO register to default low values using write-enable bits, registers the GPIO chip, and registers a power-off handler if the device property `renesas,rzv2m-pwc-power` is present. GPIO set writes a hiword-like enable bit (`offset + 16`) plus optional value bit and updates the cached bitmap. Power-off writes reset, main clock enable, and power-off control then delays before reporting failure if the system did not shut down.

## Dependencies
Uses platform MMIO mapping, gpiolib, firmware node properties, and sys-off/reboot handler infrastructure.

## Integration Points
- OF compatible: `renesas,rzv2m-pwc`.
- GPIO consumers use the registered two-line gpiochip.
- System shutdown integrates through `devm_register_power_off_handler()` when DT opts in.

## Risks
The PWC GPIO register cannot be read, so software state can diverge if firmware or another agent writes the register. Only offsets 0 and 1 are valid; direction validation catches larger offsets but `set` relies on gpiolib bounds. Power-off failure can only be detected after a fixed delay.

## Test/Build Signals
Build with `CONFIG_PWC_RZV2M`. Runtime checks include gpiochip registration, correct output toggling observed on hardware, and successful power-off when `renesas,rzv2m-pwc-power` is set.
