# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.c

## Purpose
Implements the common AMD Display Core hardware GPIO pin operations. It saves and restores GPIO register state around open/close, configures input/output/hardware/interrupt modes, and provides generic value read/write helpers used by derived GPIO pin types.

## Important APIs and Data Structures
- `dal_hw_gpio_open()` stores current register values and configures the requested `enum gpio_mode`.
- `dal_hw_gpio_get_value()` reads the `Y` register for input, output, hardware, and fast-output modes.
- `dal_hw_gpio_set_value()` writes output through `A` in normal output mode or through inverted `EN` in fast-output mode.
- `dal_hw_gpio_config_mode()` maps `GPIO_MODE_*` values to `MASK`, `A`, and `EN` register programming.
- `dal_hw_gpio_construct()` initializes the embedded `struct hw_gpio_pin` state and saved-register cache.
- `struct hw_gpio` comes from `hw_gpio.h` and supplies `base`, saved values, mux flag, and `gpio_registers`.

## Control Flow
Opening a pin calls `store_registers()`, then delegates to `dal_hw_gpio_config_mode()`. Mode programming updates `gpio->base.mode` before switching on the requested mode and touching hardware fields via `REG_UPDATE`. Closing restores `MASK`, `A`, and `EN`, resets mode to unknown, and clears `opened`. Reads and writes validate behavior by current mode and return `GPIO_RESULT_NON_SPECIFIC_ERROR` for unsupported combinations.

## Dependencies
The file depends on `dm_services.h`, `include/gpio_types.h`, `hw_gpio.h`, `reg_helper.h`, and `gpio_regs.h`. Register access is entirely through the AMD display `REG_GET`, `REG_UPDATE`, and related helper macros using `gpio->base.ctx` and the per-pin `gpio_registers` table.

## Integration Points
This is the base implementation behind `struct hw_gpio_pin_funcs` users. Specialized pins such as HPD can reuse open, set value, change mode, and close while overriding specific operations. GPIO factory and translator code supply hardware-specific register tables and IDs before callers use the generic pin interface.

## Risks
Register state restore omits mux registers, as noted by the TODO comments, so future mux use would need matching save/restore. `GPIO_MODE_OUTPUT` does not explicitly write `EN` in this implementation, so correct output-enable semantics depend on hardware field meaning and surrounding setup. `GPIO_MODE_FAST_OUTPUT` uses bitwise `~value` directly, which relies on register field masking in `REG_UPDATE`.

## Test and Build Signals
Build coverage comes from the AMD Display Core GPIO objects. Runtime signals include successful pin open/close cycles without leaked `opened` state, correct DDC fast-output behavior, and no assertion from `dal_hw_gpio_destruct()` when pins are destroyed.
