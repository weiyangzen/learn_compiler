# Research: sources/linux/drivers/gpio/gpio-cros-ec.c

## Purpose
GPIO provider for ChromeOS Embedded Controller GPIOs. It queries the EC for GPIO count and names, reads values and directions, and can set values when the system firmware permits it.

## Important APIs and Data Structures
The driver uses `struct gpio_chip` backed by `struct cros_ec_device`. It sends `EC_CMD_GPIO_GET` version 1 for count and info, `EC_CMD_GPIO_GET` version 0 for value reads, and `EC_CMD_GPIO_SET` for writes. Line names are prefixed with `EC:`.

## Control Flow
Probe inherits the fwnode from the protocol device, obtains the parent `cros_ec_device`, queries GPIO count, allocates a gpiochip, initializes EC-prefixed line names one by one, and registers the chip. Get/set strip the local prefix before sending EC commands. Direction reads query `EC_GPIO_GET_INFO` flags and map EC input/output flags to GPIO direction constants.

## Dependencies
Depends on ChromeOS EC platform data/protocol headers, the parent cros-ec device, GPIO core, and firmware support for EC GPIO commands.

## Integration Points
Platform ID is `cros-ec-gpio`. The driver relies on `dev_get_drvdata(parent)` returning `struct cros_ec_dev`. GPIO consumers see EC line names with a prefix that avoids name collisions with AP-side nets.

## Risks
The source comment states setting GPIOs is only possible when unlocked; failures propagate from EC commands. EC names may not be NUL-terminated, so name allocation uses bounded formatting. Direction is read-only; no direction callbacks are provided. All operations can sleep.

## Test and Build Signals
Build requires ChromeOS EC headers and GPIO core. Runtime signals include successful GPIO count query, name enumeration, get-direction for both input and output lines, value get/set command responses, and error logs for EC command failures.
