# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.h

## Purpose
Defines the common hardware GPIO abstraction for AMD Display Core. It describes the base pin interface, register address containers, saved state, and constructor/function prototypes used by concrete GPIO implementations.

## Important APIs and Data Structures
- `struct hw_gpio_pin` is the public base object with function table, GPIO id, instance number, current mode, open state, and `dc_context`.
- `struct hw_gpio_pin_funcs` is the polymorphic operation table for destroy, open, get/set value, set config, change mode, and close.
- `struct hw_gpio` embeds `struct hw_gpio_pin`, saved register state, mux support flag, and `const struct gpio_registers *regs`.
- `FROM_HW_GPIO_PIN()` and `HW_GPIO_FROM_BASE()` convert between base and containing GPIO objects.
- Prototypes expose construction, open/close, value access, mode configuration, and destruction helpers.

## Control Flow
This header does not execute logic, but it establishes the call shape: users call through `hw_gpio_pin_funcs`, while implementation files can downcast from `hw_gpio_pin` to `hw_gpio` and program registers according to the active mode.

## Dependencies
It includes `gpio_regs.h` for `struct gpio_registers` and relies on GPIO enums and result/config types from the broader GPIO headers included before or by users. It uses `container_of`, boolean types, and integer types provided by the kernel/driver environment.

## Integration Points
Derived pin types, including HPD, embed or wrap `struct hw_gpio` and install their own function tables. Version-specific GPIO register definitions feed the `regs` pointer so common code can program different ASIC register layouts.

## Risks
The header exposes several raw pointers whose lifetime is managed elsewhere. Any derived object must keep the embedded layout compatible with the conversion macros. The saved mux field exists but common implementation does not currently save/restore mux state.

## Test and Build Signals
Compile-time validation comes from all GPIO and HPD implementations that include this header. A strong build signal is successful type checking of function tables and conversion macros across derived pin types.
