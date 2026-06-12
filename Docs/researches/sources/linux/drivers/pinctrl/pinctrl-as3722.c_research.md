# Research: sources/linux/drivers/pinctrl/pinctrl-as3722.c

## Purpose

`pinctrl-as3722.c` implements pinctrl and GPIO support for the ams AS3722 PMIC. It exposes eight GPIO pins, multiple alternate PMIC functions, pin configuration for pull/open-drain/high-impedance modes, and gpiolib access through the parent MFD register API.

## Important APIs and Data Structures

- `struct as3722_pctrl_info` stores the parent `struct as3722`, pinctrl device, gpiochip, current mux option per pin, function/group tables, and cached GPIO mode properties.
- `as3722_pins_desc[]`, `as3722_pingroups[]`, and `as3722_pin_function[]` define eight single-pin groups and PMIC mux functions.
- `as3722_pinctrl_ops` uses `pinconf_generic_dt_node_to_map_pin()` and pinctrl-utils map freeing.
- `as3722_pinmux_ops` sets function selection and handles GPIO request/direction integration.
- `as3722_pinconf_ops` supports bias disable/up/down, high impedance, open drain, and default bias as cached mode properties.
- `as3722_gpio_chip` provides sleepable GPIO get/set/direction and IRQ lookup.

## Control Flow

Probe attaches the child platform device to the parent's firmware node, gets the parent AS3722 MFD data, fills table pointers, registers pinctrl, copies the gpiochip template, adds the gpiochip, and adds a pin range.

Function selection writes the GPIO IOSF field in the AS3722 GPIO control register. Some output-like PMIC functions also force the GPIO mode field to output VDDH and update cached `mode_prop`. GPIO direction maps cached pinconf mode flags into hardware mode values via `as3722_pinctrl_gpio_get_mode()`. GPIO get reads the control register to decide whether to sample signal-in or signal-out, applies inversion, and returns the logical value. GPIO set writes the signal-out register with inversion awareness.

## Dependencies

The driver depends on the AS3722 MFD API (`as3722_read`, `as3722_update_bits`, `as3722_irq_get_virq`), platform devices, fwnode/property handling, gpiolib, pinctrl/pinmux/pinconf, and generic DT pinconf helpers.

## Integration Points

It binds `ams,as3722-pinctrl` / platform alias `as3722-pinctrl` as a child of the AS3722 MFD. It provides pinctrl states for PMIC GPIO function selection, gpiolib lines for GPIO users, and maps GPIO offsets to parent PMIC IRQ virqs.

## Risks

- Pinconf settings are cached in `gpio_control[].mode_prop` and are not immediately written until direction changes or mux paths program mode.
- `as3722_pinctrl_gpio_request_enable()` rejects GPIO use when `io_function` is nonzero, so state tracking must remain synchronized with mux writes.
- High-impedance plus GPIO direction returns `-EINVAL`; DT configurations using that with GPIO mode may fail late.
- The driver is sleepable because all register access goes through the PMIC bus/MFD layer.

## Test/Build Signals

Build signals require AS3722 MFD, GPIO, pinctrl, and OF/property support. Runtime signals include successful child probe, eight GPIOs registered, DT pinctrl state application for PMIC functions, correct GPIO get/set with inversion, and valid IRQ mapping via `to_irq`.
