# Research: sources/linux/drivers/gpio/gpio-madera.c

## Purpose
This driver exposes GPIOs on Cirrus Logic Madera codec MFD devices. It supports multiple codec variants, reads/writes GPIO control registers through regmap, and registers a fixed pin range linking GPIO lines to the Madera pinctrl driver.

## Important APIs/Data Structures
`struct madera_gpio` stores the parent `struct madera` and gpiochip. The template gpiochip provides request/free through generic pinctrl helpers, get_direction, direction input/output, get, set, and generic pin configuration. Variant constants determine `ngpio`.

## Control Flow
Probe obtains the parent Madera object, copies the gpiochip template, sets the parent pointer, selects GPIO count by codec type, chooses a legacy fixed base from platform data or dynamic base, registers the gpiochip, and adds a pin range named `madera-pinctrl`. GPIO operations compute register offset as two registers per GPIO.

## Dependencies
It depends on Madera MFD core, platform data, Madera register definitions, regmap, pinctrl/gpio generic helpers, and platform-driver registration.

## Integration Points
The platform device name and alias are `madera-gpio`. It has a soft dependency on `pinctrl-madera` and explicitly registers the GPIO-to-pinctrl range because the mapping is fixed in silicon.

## Risks
Unknown Madera variants fail probe. Pin range registration failure occurs after gpiochip registration and is returned as probe failure, so cleanup relies on devm. Register offset calculations assume every supported variant uses the same two-register stride per GPIO.

## Test/Build Signals
Build signals include Madera MFD/pinctrl dependencies. Runtime tests should cover each supported codec type, legacy base handling, direction and value register updates, generic pinconf integration, pin range registration, and unknown variant rejection.
