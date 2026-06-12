# Research: sources/linux/drivers/pinctrl/pinctrl-axp209.c

## Purpose
This file implements pinctrl and GPIO support for X-Powers AXP20x-family PMIC GPIO pins, covering AXP209, AXP22x, and AXP813 descriptions. It maps PMIC GPIO control registers into pinctrl functions such as GPIO input/output, LDO, and ADC where supported.

## Important APIs/Data Structures
- `struct axp20x_pctrl_desc` describes variant pins, LDO-capable mask, ADC-capable mask, GPIO status offset, and ADC mux value.
- `struct axp20x_pinctrl_function` stores function name, mux value, and group list.
- `struct axp20x_pctl` contains the gpiochip, parent regmap, pinctrl device, device pointer, variant descriptor, and function descriptors.
- Static descriptors define `axp20x_data`, `axp22x_data`, and `axp813_data`, plus pin arrays for 4-pin AXP209 and 2-pin AXP22x/AXP813 variants.

## Control Flow
`axp20x_pctl_probe()` verifies the OF node, obtains parent `struct axp20x_dev` and regmap, allocates state, configures a sleeping gpiochip, selects variant data via OF match, builds function/group arrays, registers pinctrl, registers the gpiochip, then adds a pin range. GPIO reads use either `AXP20X_GPIO20_SS` or the special GPIO3 control register. Direction and output paths translate generic GPIO operations into PMIC function fields. Pinmux setup validates whether LDO or ADC functions are supported by the variant masks; LDO muxing is intentionally left to the regulator framework.

## Dependencies
- Parent MFD driver must provide `struct axp20x_dev` and `regmap`.
- Uses Linux platform driver, OF matching, gpiochip, pinctrl, pinmux, and generic pinconf mapping helpers.
- Register definitions come from `<linux/mfd/axp20x.h>`.

## Integration Points
- Platform driver name is `axp20x-gpio`.
- OF compatibles: `x-powers,axp209-gpio`, `x-powers,axp221-gpio`, and `x-powers,axp813-gpio`.
- GPIO direction operations integrate with pinctrl through `pinctrl_gpio_direction_input` and `gpio_set_direction`.
- LDO mode integrates indirectly with regulator users because the driver avoids toggling LDO mux bits directly.

## Risks
- AXP209 GPIO3 has a different register layout and special-case status handling; generic GPIO0-2 paths cannot be reused for it.
- LDO and ADC group construction depends on variant masks; incorrect masks expose invalid muxes or hide valid ones.
- The driver has no pinconf operations despite using generic DT group mapping; only pinmux and GPIO behavior are implemented.
- `axp20x_group_pins()` casts from the pin descriptor storage, so descriptor layout assumptions should be kept in mind during API changes.

## Test/Build Signals
- Build signal is successful compilation with MFD AXP20x, regmap, GPIO, and pinctrl support.
- Runtime validation should cover all matched variants, GPIO input/output and direction, GPIO3 on AXP209, ADC mux selection where supported, LDO mux non-interference with regulator control, pin range registration, and probe failure when parent drvdata is absent.
