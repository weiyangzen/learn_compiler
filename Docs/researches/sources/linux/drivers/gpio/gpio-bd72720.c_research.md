# Research: sources/linux/drivers/gpio/gpio-bd72720.c

## Purpose
This driver exposes GPIO/GPO functionality for ROHM BD72720 and BD73900 MFD devices. It supports output lines, selected input status, valid-line masking, and open-drain versus CMOS output configuration.

## Important APIs/Data Structures
- `struct bd72720_gpio` stores the GPIO chip, parent device, regmap, and line validity mask.
- Offset tables map logical GPIO offsets to PMIC registers.
- `enum bd72720_gpio_state` and register bit macros encode line states and output modes.
- `bd72720gpo_chip` is the template GPIO chip.

## Control Flow
`gpo_bd72720_probe()` copies the template chip, attaches the parent firmware node and regmap, configures the line count and valid mask from platform ID/device data, and registers the chip. Get callbacks distinguish true input state from output latch reads. Set and config callbacks update PMIC registers through regmap.

## Dependencies
The file depends on ROHM BD72720 MFD headers, regmap, platform device IDs, OF/property access through the parent, and gpiolib.

## Integration Points
It is selected by `CONFIG_GPIO_BD72720` and binds to platform IDs for BD72720/BD73900 GPIO child devices. The parent MFD supplies the device tree node and regmap.

## Risks
Logical offsets do not map uniformly to hardware registers, so table accuracy is critical. Valid-mask setup prevents exposing unavailable pins. Input status and output latch reads have different sources and must not be confused.

## Test/Build Signals
Build coverage validates MFD register constants and GPIO chip callbacks. Runtime signals include parent regmap availability, platform ID matching, valid-mask initialization, and GPIO registration.
