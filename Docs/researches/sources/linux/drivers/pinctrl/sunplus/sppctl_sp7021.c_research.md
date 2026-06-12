# Research: sources/linux/drivers/pinctrl/sunplus/sppctl_sp7021.c

## Purpose
This file is the SP7021-specific pin catalog for the Sunplus pin controller. It does not register a platform driver itself; instead it exports the SoC's GPIO pin names, pin descriptors, muxable pin list, mux groups, and function table consumed by the shared Sunplus pinctrl implementation declared through `sppctl.h`.

## Important APIs/Data Structures
The file builds numeric pin IDs with `D(x, y)` and names with `D_PIS(x, y)`, then wraps them as `PINCTRL_PIN()` entries through `P(x, y)`. Public arrays include `sppctl_gpio_list_s`, `sppctl_pins_gpio`, `sppctl_pins_all`, `sppctl_pmux_list_s`, and matching `*_sz` size symbols. Function grouping uses `struct sppctl_grp` arrays populated with `EGRP()`, and `sppctl_list_funcs` uses `FNCN()` for per-pin mux fields plus `FNCE()` for encoded group mux fields. The function list intentionally reserves the first two entries as dummy compatibility slots.

## Control Flow
There is no executable probe path in this file. Runtime control comes from the shared SP7021 pinctrl driver looking up exported tables: it enumerates pins from `sppctl_pins_all`, exposes GPIO-capable pins from `sppctl_pins_gpio`, presents mux names from `sppctl_pmux_list_s`, and resolves requested pin functions through `sppctl_list_funcs`. Group functions point to `sp7021grps_*` arrays that map a logical function selection to one or more physical pin sets.

## Dependencies
The source depends on Linux pinctrl descriptors from `<linux/pinctrl/pinctrl.h>`, GPIO driver declarations from `<linux/gpio/driver.h>`, and Sunplus-local macros/types from `sppctl.h`. The correctness of `FNCN`, `FNCE`, `EGRP`, `pinmux_type_fpmx`, and `pinmux_type_grp` is defined outside this file.

## Integration Points
The exported symbols integrate with the rest of the Sunplus pin controller as a data backend. Board device trees select function names such as `SPI_FLASH`, `SD_CARD`, `UA0`, `HDMI_TX`, `LCDIF`, `I2C_SLAVE`, or per-pin functions such as `PWM0`, `UA1_TX`, and `GPIO_INT0`; the common driver translates those strings into register offsets, bit positions, and pin groups from this file. `pinctrl_pin_desc` entries also feed pinctrl core pin numbering and debug output.

## Risks
The tables are dense and hand-maintained, so off-by-one pin IDs, stale group selector values, or incorrect register/bit fields can silently route a peripheral to the wrong pad. Some group arrays share pins with other functions, making conflict behavior dependent on common-driver strictness. The dummy entries at the front of `sppctl_list_funcs` are a compatibility constraint; removing or reordering them could break function IDs expected by older bindings or consumers.

## Test/Build Signals
Build coverage comes from compiling the Sunplus pinctrl driver that includes or links these exported tables. Useful validation signals are successful registration of all `sppctl_pins_all` entries, correct pin names in pinctrl debugfs, and device-tree pinmux requests resolving to the expected function/group without `EINVAL`. Hardware-level signals are peripheral bring-up on alternate groups, especially shared functions such as SPI flash, HDMI TX, audio interfaces, USB debug/I2C, and probe ports.
