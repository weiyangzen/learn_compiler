# Research: sources/linux/drivers/gpio/gpio-max732x.c

## Purpose
This I2C driver supports Maxim MAX7319/MAX7320-MAX7327 port expanders with 8 or 16 ports. It handles variant-specific input/output/open-drain capabilities, optional second I2C address group, and optional nested interrupt support.

## Important APIs/Data Structures
`max732x_features` encodes each variant's group A/B port layout and interrupt capability. `struct max732x_chip` stores the gpiochip, main and dummy I2C clients, direction masks, group-A mask, lock, output shadow registers, and optional IRQ state. Key functions include byte/word I2C helpers, GPIO get/set/multiple/direction callbacks, `max732x_setup_gpio`, IRQ setup and handlers, and probe.

## Control Flow
Probe obtains platform data or minimal OF data, allocates state, derives gpiochip capabilities from the variant ID, creates a dummy client for the second group when needed, reads initial output registers, optionally sets up IRQ support, registers the gpiochip, and stores client data. GPIO set operations update shadow bytes under a mutex and write the appropriate group address. IRQ handling reads status/trigger data, applies rising/falling masks, and dispatches nested child IRQs.

## Dependencies
It depends on I2C SMBus/master transfers, platform data `linux/platform_data/max732x.h`, optional `CONFIG_GPIO_MAX732X_IRQ`, mutexes, and gpiolib.

## Integration Points
I2C IDs and OF compatibles cover `max7319` through `max7327`. Some 16-port devices use two I2C addresses: group A at `0x60 | addrbits` and group B at `0x50 | addrbits`.

## Risks
Interrupt support is compile-time optional; devices with IRQs warn but still probe when disabled. Direction capability depends on feature encoding, so wrong IDs expose wrong line types. Open-drain input mode is implemented by writing high, which depends on expander semantics. Group address validation rejects unexpected I2C address high bits.

## Test/Build Signals
Build signals include optional IRQ code paths and I2C driver registration. Runtime tests should cover every variant feature mask, group-A/group-B address handling, dummy client creation, input-only/output-only/open-drain behavior, set_multiple, IRQ mask/type/pending logic, and no-platform-data rejection outside OF.
