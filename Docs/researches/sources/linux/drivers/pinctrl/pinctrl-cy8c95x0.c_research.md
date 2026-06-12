# Research: sources/linux/drivers/pinctrl/pinctrl-cy8c95x0.c

## Purpose
This driver supports Cypress CY8C95x0 I2C GPIO expanders with pinctrl, GPIO, PWM/GPIO muxing, pin configuration, and optional interrupt-controller behavior. It handles 20-, 40-, and 60-pin variants with direct and PORTSEL-muxed register spaces.

## Important APIs/Data Structures
- `struct cy8c95x0_pinctrl` contains regmap, I2C/IRQ mutexes, IRQ trigger/mask bitmaps, push-pull state, pin mapping bitmap, variant pin/port counts, gpiochip, device, pinctrl descriptor/device, and optional reset GPIO.
- Register macros describe direct access, muxed drive-mode, PWM, direction, watchdog, command, and device ID registers.
- Regmap range configuration maps PORTSEL-muxed registers into virtual regmap offsets.
- `cy8c9560_pins` and `cy8c95x0_groups` provide the maximum pin/group naming set, truncated by variant pin count.

## Control Flow
`cy8c95x0_probe()` allocates state, derives the variant pin count from I2C/OF/ACPI match data, adjusts the regmap range, enables `vdd`, optionally releases reset, initializes regmap, builds the logical-to-hardware pin map with the four-bit GPort2 gap, initializes mutexes, handles DMI/ACPI IRQ discovery, optionally sets up IRQs, registers pinctrl, then registers the GPIO chip. Register helpers translate logical pin operations into either direct, quick-path, or virtual muxed regmap offsets and maintain cache consistency for write-clear drive-mode registers. GPIO callbacks delegate direction through pinctrl, read/write per-pin or multi-pin values, and use generic config for pinconf. Pinmux exposes `gpio` and `pwm`; selecting PWM sets mode, direction, and output high. IRQ handling masks/unmasks via bitmaps, programs hardware masks on bus unlock, filters pending bits against edge/level trigger state, and dispatches nested IRQs.

## Dependencies
- I2C SMBus byte data, regmap, regulator, GPIO descriptor, DMI/ACPI/OF matching, gpiochip, pinctrl, pinmux, pinconf, IRQ, bitmap helpers, and mutex APIs.
- Compatible strings: `cypress,cy8c9520`, `cypress,cy8c9540`, `cypress,cy8c9560`; ACPI ID `INT3490`.
- Optional reset GPIO and required `vdd` regulator are part of probe sequencing.

## Integration Points
- Registers an I2C driver named `cy8c95x0-pinctrl`.
- Pinctrl maps DT pin nodes through `pinconf_generic_dt_node_to_map_pin`.
- GPIO chip exposes get/set multiple, direction, and generic pin configuration.
- Optional GPIO IRQ domain is attached when `client->irq` is available; ACPI boards can provide IRQ GPIO mapping through DMI data.

## Risks
- The CY8C95x0 register model has a four-bit gap and muxed registers behind PORTSEL; all multi-bit operations rely on correct bitmap scatter/gather and regmap range setup.
- Drive-mode write-clear side effects are emulated in cache; cache incoherence would affect pinconf reads.
- Level IRQ handling loops while the line remains active, which can repeatedly invoke nested handlers if consumers do not clear the condition.
- GPIO get returns 0 on regmap read failure because gpiolib value APIs cannot report errors.
- Variant pin counts must match virtual regmap range limits or register accesses can address invalid space.

## Test/Build Signals
- Build requires I2C, regmap, GPIO, pinctrl, IRQ, regulator, ACPI/DMI where enabled.
- Runtime checks should cover detection by device ID, all three pin-count variants, vdd/reset sequencing, GPIO direction/value and multiple I/O, PWM mode, pinconf drive/bias/direction modes, IRQ mask/type/pending behavior, ACPI IRQ override, and regcache behavior across muxed drive registers.
