# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.c

## Purpose
Implements the hardware Hot Plug Detect GPIO specialization. It builds on generic GPIO behavior while adding HPD interrupt sense reads and HPD debounce/toggle filter configuration.

## Important APIs and Data Structures
- `dal_hw_hpd_init()` allocates and constructs a `struct hw_hpd`.
- `dal_hw_hpd_get_pin()` returns the embedded `struct hw_gpio_pin` for a higher-level `struct gpio`.
- `dal_hw_hpd_get_value()` reads `DC_HPD_SENSE_DELAYED` in interrupt mode and otherwise delegates to `dal_hw_gpio_get_value()`.
- `dal_hw_hpd_set_config()` programs connect and disconnect interrupt delays from `struct gpio_config_data`.
- The local `funcs` table reuses generic GPIO operations for open, set value, change mode, and close.

## Control Flow
Initialization validates the instance number, allocates `hw_hpd`, and calls `dal_hw_hpd_construct()`. The constructor initializes the base GPIO then installs the HPD-specific function table. Destroy downcasts from `hw_gpio_pin`, destructs the base, frees the object, and nulls the caller pointer. Value reads branch on `GPIO_MODE_INTERRUPT`; configuration writes delay fields divided by ten into `toggle_filt_cntl`.

## Dependencies
The file depends on `dm_services.h`, GPIO interface/types headers, `hw_gpio.h`, `hw_hpd.h`, `reg_helper.h`, and `hpd_regs.h`. It calls `dal_gpio_get_hpd()` from the GPIO interface and uses HPD register metadata from `struct hpd_registers` and `struct hpd_sh_mask`.

## Integration Points
HPD pins are exposed through the same `hw_gpio_pin` interface as other GPIOs, letting higher-level GPIO code use common open/close operations. The interrupt path integrates with display hotplug handling by reading the delayed HPD sense status rather than the generic GPIO `Y` bit.

## Risks
If `en > GPIO_DDC_LINE_MAX`, the code sets `*hw_hpd = NULL` but does not return before later allocation, which may be intentional unreachable-after-assert behavior but is fragile. Delay programming divides by ten, so callers must pass units matching this hardware encoding. `dal_hw_hpd_get_pin()` assumes `dal_gpio_get_hpd()` returns a valid object.

## Test and Build Signals
Build coverage requires HPD register tables and the GPIO interface to match this function table. Runtime signals are correct hotplug interrupt debounce behavior, valid HPD sense readings in interrupt mode, and no leaks or stale pointers after destroy.
