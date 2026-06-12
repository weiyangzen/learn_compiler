# Research: sources/linux/drivers/pinctrl/pinctrl-amdisp.h

## Purpose

`pinctrl-amdisp.h` defines the static AMDISP pin, group, and function metadata used by `pinctrl-amdisp.c`.

## Important APIs and Data Structures

- `amdisp_pins[]` declares three pins named `GPIO_0`, `GPIO_1`, and `GPIO_2`.
- `AMDISP_GPIO_PINS()` creates one-pin arrays for each GPIO group.
- `amdisp_range_pins[]` and `amdisp_range_pins_name[]` describe the gpiochip pin range and public GPIO names.
- `enum amdisp_functions` currently contains `mux_gpio` and `mux_NA`, though only `gpio` is instantiated.
- `struct amdisp_function` and `amdisp_functions[]` describe the single `gpio` function and its three groups.
- `struct amdisp_pingroup` and `amdisp_groups[]` describe one group per GPIO line.

## Control Flow

The header only contributes static initializers. `pinctrl-amdisp.c` reads these tables through `struct amdisp_pinctrl_data` to answer pinctrl group queries and size the gpiochip/range.

## Dependencies

It assumes pinctrl macros and `ARRAY_SIZE` are available through the including C file's headers. The table definitions are private to the including translation unit.

## Integration Points

The group names `gpio0`, `gpio1`, and `gpio2` must match the GPIO range names and function group list so pinctrl and gpiolib expose consistent line names.

## Risks

- `struct amdisp_pingroup.funcs` is `unsigned int *`, but the initializer casts an `int[]`, which is type-loose static compound data.
- The header defines function metadata that the C file does not expose through `pinmux_ops`, so it is currently descriptive rather than functional.
- Like other table headers, including it from multiple C files would duplicate static definitions.

## Test/Build Signals

Signals are successful compilation of `pinctrl-amdisp.c`, pinctrl reporting three groups, and gpiolib showing names `gpio0`, `gpio1`, and `gpio2`.
