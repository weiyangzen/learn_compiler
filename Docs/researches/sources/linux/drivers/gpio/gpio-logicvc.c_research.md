# Research: sources/linux/drivers/gpio/gpio-logicvc.c

## Purpose
This driver exposes the GPIO bits embedded in Xylon LogiCVC display controller registers. It provides nine output-capable GPIOs split across the main control and power-control registers.

## Important APIs/Data Structures
`struct logicvc_gpio` stores a gpiochip and regmap. Constants define the control register, power-control register, and bit ranges. `logicvc_gpio_offset` maps logical offsets to register and bit mask; callbacks implement get, set, and output direction.

## Control Flow
Probe first tries to reuse a syscon regmap from the parent node. If that fails, it maps its own resource and creates an MMIO regmap. It then fills a dynamic gpiochip with nine GPIOs and registers it. Set and get operations translate offsets and use regmap read/update-bits.

## Dependencies
It depends on OF platform probing, `syscon_node_to_regmap`, optional direct MMIO regmap initialization, and gpiolib.

## Integration Points
The OF compatible is `xylon,logicvc-3.02.a-gpio`. The driver can integrate either as a child of a syscon-backed parent or as a standalone register-mapped node.

## Risks
GPIOs are effectively output-only, but no `get_direction` or `direction_input` callback is supplied. The typo-like match table symbol name `logicivc_gpio_of_table` is harmless but notable for searches. Parent syscon fallback changes resource ownership expectations depending on DT layout.

## Test/Build Signals
Build signals are regmap/syscon dependencies and platform driver registration. Runtime validation should cover parent-regmap and direct-regmap probe paths, offset mapping across both registers, output writes, and failure handling when OF address resources are missing.
