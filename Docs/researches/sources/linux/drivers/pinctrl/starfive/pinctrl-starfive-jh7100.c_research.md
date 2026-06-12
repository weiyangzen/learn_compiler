# Research: sources/linux/drivers/pinctrl/starfive/pinctrl-starfive-jh7100.c

## Purpose
This file implements the StarFive JH7100 pinctrl, GPIO, and GPIO interrupt driver. Unlike JH7110, it is a self-contained driver with its own pin tables, DT parser, pinmux, pinconf, GPIO chip, IRQ chip, and probe path.

## Important APIs/Data Structures
`struct starfive_pinctrl` holds the gpio chip, pinctrl GPIO range, spinlock, GPIO and padctl MMIO bases, pinctrl device, and a mutex for dynamic group/function registration. `starfive_pins[]` describes GPIO and function-share pins. Pinmux values are decoded by helpers such as `starfive_pinmux_to_gpio()`, `starfive_pinmux_to_dout()`, `starfive_pinmux_to_doen()`, and `starfive_pinmux_to_din()`.

The driver defines pad configuration masks for slew, bias, input enable, Schmitt, and drive strength, plus a custom pinconf parameter for strong pull-up when custom pinconf support is enabled.

## Control Flow
Probe maps `gpio` and `padctl` resources, enables the clock, deasserts reset, registers pinctrl, optionally writes `starfive,signal-group`, derives GPIO pin base from `IO_PADSHARE_SEL`, registers a GPIO chip and IRQ chip when GPIOs are available, and enables pinctrl.

`starfive_dt_node_to_map()` creates dynamic groups from child nodes under a function node. A child can specify either `pinmux` for muxing or `pins` for config-only groups, but not both. Pinmux groups also create mux maps; all groups may add config maps after generic pinconf parsing.

`starfive_set_mux()` writes per-GPIO DOUT/DOEN registers and optional GPI input select registers. Pinconf operations read/write padctl fields. GPIO direction operations reuse pinmux programming to switch between GPIO input and output. IRQ operations manage GPIOIE/GPIOIC and configure edge/level semantics.

## Dependencies
The implementation depends on pinctrl generic group/function helpers, generic pinconf parsing, gpiolib, gpiolib IRQ chip support, clocks, resets, OF, MMIO accessors, and the StarFive DT pinctrl binding values used inside encoded `pinmux` cells.

## Integration Points
The OF compatible is `starfive,jh7100-pinctrl`. DT consumers provide function nodes with child groups and `pinmux`/`pins` properties. The driver exposes a GPIO controller with IRQ support and maps GPIOs to pinctrl through `starfive_gpio_add_pin_ranges()`.

## Risks
The `starfive,signal-group` setting can make all GPIOs unavailable (`IO_PADSHARE_SEL` value 0) or shift the GPIO pin base to function-share ranges, so board DT must match hardware routing. Dynamic group/function registration is serialized, but bad DT pinmux encodings can still target invalid GPIO-related registers. IRQ setup is tied to a single parent IRQ and 64 GPIOs. Drive-strength conversion uses a compact mapping; unexpected arguments may round rather than exactly match requested current.

## Test/Build Signals
Build with `CONFIG_PINCTRL_STARFIVE_JH7100`. Runtime signals include successful resource mapping for `gpio` and `padctl`, clock/reset enable, `StarFive GPIO chip registered`-style GPIO registration through dev_info paths, and working pinctrl state application. Tests should cover DT groups using both `pinmux` and `pins`, GPIO input/output, bias/drive/slew pinconf, and all interrupt trigger types.
