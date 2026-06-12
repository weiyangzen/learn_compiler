# Research: sources/linux/drivers/pinctrl/pinctrl-mlxbf3.c

## Purpose

This file implements the NVIDIA BlueField-3 pinctrl driver for switching 56 GPIO-capable pins between hardware-controlled mode and software GPIO mode. It is a compact ACPI-matched platform driver that writes firmware-control set/clear registers and exposes GPIO ranges for companion GPIO controllers.

## Important APIs/Data Structures

- `struct mlxbf3_pinctrl` stores four MMIO register windows for set/clear control of two GPIO banks, the device, pinctrl device, and a GPIO range field.
- `mlxbf3_pins` defines 56 pin descriptors named `gpio0` through `gpio55`.
- `mlxbf3_pinctrl_single_group_names` defines one dummy group per pin.
- `mlxbf3_pmx_funcs` exposes `hwfunc` and `gpiofunc`.
- `mlxbf3_pinctrl_gpio_ranges` maps pinctrl pins to GPIO bases 480 and 456 for two ranges.
- `mlxbf3_pmx_set()` and `mlxbf3_gpio_request_enable()` write set/clear registers to select software or hardware control.

## Control Flow

Probe allocates state, maps four platform resources for set0, clear0, set1, and clear1 registers, registers and initializes the pinctrl device, enables it, and adds two GPIO ranges. Group accessors expose one group per pin. Function accessors expose two functions. Mux setting writes to the clear register for hardware mode and the set register for software GPIO mode, selecting register bank 0 for pins 0-31 and bank 1 for pins 32-55. GPIO requests always force the requested pin into software-controlled mode.

## Dependencies

The driver depends on platform MMIO resources, ACPI match ID `MLNXBF34`, pinctrl core, pinmux APIs, and raw MMIO writes. It does not use OF, pinconf, or gpiolib registration directly.

## Integration Points

The platform driver registers with `module_platform_driver()` and matches ACPI systems. Pinctrl clients select `hwfunc` or `gpiofunc`; GPIO consumers rely on the added pinctrl GPIO ranges and the `gpio_request_enable` callback to switch firmware control to software GPIO mode. A separate GPIO driver is expected to own the actual GPIO line operations.

## Risks

`mlxbf3_pmx_funcs` declares only one group name per function, but `mlxbf3_pmx_get_groups()` reports `MLXBF3_MAX_GPIO_PINS` groups, which means it returns a group count larger than the underlying group-name array. That may be intentional shorthand for all single-pin groups, but it is a visible consistency risk. `mlxbf3_get_group_pins()` returns the address of the stack/local selector parameter, which is not stable after return and can break pinctrl users expecting persistent pin arrays. There is no selector range validation in mux paths.

## Test/Build Signals

Build signals include platform, ACPI, MMIO, and pinctrl support. Runtime checks should verify all four resources map, pinctrl registration and enable succeed, GPIO ranges align with the companion GPIO numbering, hardware/software mux writes hit the expected bank registers, and GPIO requests force software mode for pins below and above 32.
