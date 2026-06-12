# Research: sources/linux/drivers/gpio/gpio-adnp.c

## Purpose
This I2C driver supports Avionic Design N-bit GPIO expanders. It provides GPIO direction, get/set, debug display, and optional interrupt-controller functionality over SMBus byte transactions.

## Important APIs/Data Structures
- `struct adnp` contains the `i2c_client`, `gpio_chip`, cached IRQ masks/rise/fall settings, register shift, and an I2C mutex.
- Register macros such as `GPIO_DDR()`, `GPIO_PLR()`, `GPIO_IER()`, `GPIO_ISR()`, and `GPIO_PTR()` derive register offsets from the expander width.
- `adnp_irq_chip` and `gpio_irq_chip` integrate expander interrupts with gpiolib.

## Control Flow
`adnp_i2c_probe()` reads `nr-gpios`, validates the count, initializes locking, then calls `adnp_gpio_setup()`. GPIO callbacks lock the I2C bus, read or update direction/data registers, and write back values. If the firmware marks the device as an interrupt controller, setup installs a threaded IRQ handler that reads pending status and dispatches nested GPIO IRQs.

## Dependencies
The driver depends on I2C SMBus byte access, gpiolib, interrupt support, firmware properties, and mutexes because all hardware access can sleep.

## Integration Points
It is selected by `CONFIG_GPIO_ADNP`, binds to `ad,gpio-adnp` or I2C ID `gpio-adnp`, and uses `devm_gpiochip_add_data()` to expose the expander.

## Risks
The expander state is accessed one byte at a time, so locking is essential around read-modify-write sequences. Incorrect `nr-gpios` changes register shift behavior. IRQ type programming relies on cached edge masks matching hardware interrupt enable state.

## Test/Build Signals
Build signals cover I2C and IRQ APIs. Runtime signals include successful `nr-gpios` parsing, SMBus reads/writes, optional threaded IRQ registration, and GPIO line registration.
