# Research: sources/linux/drivers/pinctrl/pinctrl-upboard.c

## Purpose
This driver exposes the UP Board and UP Squared HAT header FPGA pin routing as Linux pinctrl, pinmux, and forwarded GPIO state. It maps board-specific header pins to FPGA register bits, supports function modes for UART/I2C/SPI/I2S/PWM/ADC blocks, and presents a sparse GPIO chip that forwards external GPIO descriptors while keeping the FPGA mux bits synchronized.

## Important APIs and Data Structures
Key local data types are `struct upboard_pin`, `struct upboard_pingroup`, `struct upboard_pinctrl_data`, `struct upboard_pinctrl`, and `struct upboard_pinctrl_map`. The static UP and UP2 tables define pin descriptors, header pin order, group pins, per-pin modes, function group lists, and `struct pinfunction` entries. Operational APIs are `upboard_pinctrl_set_mux()`, `upboard_pinctrl_gpio_request_enable()`, `upboard_pinctrl_gpio_disable_free()`, `upboard_pinctrl_gpio_set_direction()`, GPIO forwarder callbacks, and `upboard_pinctrl_probe()`.

## Control Flow
Probe obtains parent `struct upboard_fpga` data, selects the UP or UP2 pin/function tables by FPGA type, verifies the board through DMI, allocates per-pin `regmap_field` handles for function, enable, and direction bits, registers pinctrl, then dynamically registers generic groups and functions. It installs board-default pinctrl maps, selects the default state, enables the pinctrl device, allocates a `gpiochip_fwd`, wires request/free/direction callbacks, registers the forwarded chip, and adds a sparse pin range for header-visible pins. Mux selection iterates over each pin in the selected group, either programming function mode or enabling GPIO mode and committing input/output direction.

## Dependencies
The file depends on the UP Board FPGA MFD state, `regmap_field` accessors, DMI matching, the generic pinctrl group/function helpers, the pinmux core, gpiolib, and the `GPIO_FORWARDER` namespace. It requires platform data from the parent FPGA device and ACPI/DMI identity for supported boards.

## Integration Points
The pinctrl descriptor plugs into the generic pinctrl core through `pinctrl_ops` and `pinmux_ops`. Default maps bind function groups to Intel LPSS devices such as `INT3452:00`, `INT3452:01`, and `INT3452:02`. GPIO users enter through the forwarded GPIO chip; requests first claim the pinctrl GPIO path and then bind an external GPIO descriptor by board header index.

## Risks
The register tables are board-specific, so wrong bit-to-pin mapping can silently route a header pin to the wrong peripheral. `upboard_pinctrl_set_function()` rejects pins without a function bit, which is correct but makes table accuracy critical. DMI matching limits support to known board names. GPIO request failure must unwind both pinctrl claims and forwarded descriptors; this code does that, but regressions here could leave pins claimed or externally enabled.

## Test and Build Signals
Build coverage requires `pinctrl-upboard.c` and GPIO forwarder symbols to compile with the UP Board FPGA support. Runtime signals include successful probe, default pinctrl selection, GPIO chip forwarder registration, and correct `pin_dbg_show` modes. Useful validation is requesting header GPIOs, changing directions, and selecting default mapped functions on UP and UP2 hardware.
