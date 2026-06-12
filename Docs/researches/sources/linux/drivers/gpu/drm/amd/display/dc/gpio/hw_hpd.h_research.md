# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.h

## Purpose
Declares the HPD GPIO hardware object and its public creation/access helpers. It gives HPD pins a generic GPIO base plus HPD-specific register, shift, and mask tables.

## Important APIs and Data Structures
- `struct hw_hpd` embeds `struct hw_gpio base` and carries HPD register metadata.
- `HW_HPD_FROM_BASE()` converts a `struct hw_gpio_pin *` to the containing `struct hw_hpd`.
- `dal_hw_hpd_init()` allocates/initializes an HPD pin.
- `dal_hw_hpd_get_pin()` exposes the embedded generic pin.

## Control Flow
The header establishes the HPD object layout used by the implementation. Runtime dispatch still occurs through the embedded `hw_gpio_pin.funcs` installed by `hw_hpd.c`.

## Dependencies
It includes `hpd_regs.h` and relies on `struct hw_gpio`, `struct gpio`, `enum gpio_id`, and `struct dc_context` from surrounding GPIO/display headers.

## Integration Points
This header is the bridge between the generic GPIO pin layer and HPD-specific register programming. GPIO factory code can allocate HPD objects while higher layers can treat them as generic `hw_gpio_pin` instances.

## Risks
The downcast macro assumes the embedded layout remains `hw_hpd -> hw_gpio -> hw_gpio_pin`. Any layout change would break callers. The header does not declare ownership details for allocated HPD objects, leaving destruction protocol to the function table.

## Test and Build Signals
Compile-time signals include successful inclusion by HPD implementation and GPIO creation code. Runtime validation comes from HPD hotplug events using this object without invalid downcasts.
