# Research: sources/linux/drivers/misc/ti_fpc202.c

## Purpose
`ti_fpc202.c` drives the TI FPC202 dual port controller. It exposes the chip as a GPIO controller, LED controller for LED-capable GPIO outputs, and an I2C ATR bridge with two downstream ports and two aliases per port.

## Important APIs/Data Structures
`struct fpc202_priv` owns the I2C client, optional enable GPIO, `gpio_chip`, `i2c_atr`, LED array, mutexes, address caches, and probed-port bitmap. `struct fpc202_led` wraps a `led_classdev`, GPIO offset, GPIO descriptor claim, and mode. Important callbacks are `fpc202_gpio_*`, `fpc202_led_*`, `fpc202_attach_addr()`, `fpc202_detach_addr()`, `fpc202_probe_port()`, and `fpc202_probe()`.

## Control Flow
Probe allocates private data, enables the chip if an enable GPIO exists, registers a 28-line gpiochip, creates an I2C ATR instance, registers LED child nodes, then scans child nodes with `reg` properties as downstream ports. Each port gets two deterministic aliases and initializes translation entries to an invalid address. GPIO callbacks read/write the FPC202 input/output registers; LED callbacks program mode, PWM, and blink registers; ATR callbacks update MOD/AUX translation registers and local caches. Remove deletes adapters, releases claimed LED GPIOs, releases LED devres, destroys mutexes, deletes ATR, disables the chip, and removes the gpiochip.

## Dependencies
The driver depends on I2C SMBus byte operations, `i2c-atr`, gpiolib, LED classdev, OF child-node parsing, optional enable GPIO, and devres groups. It imports the `I2C_ATR` namespace.

## Integration Points
Device-tree child nodes serve two roles: LED children use GPIO offsets in `reg`, and I2C bus children use port ids in `reg`. The gpiochip exposes all FPC202 GPIOs, but LED-capable output lines can be claimed by LED class devices to prevent conflicting GPIO control. The ATR layer calls into this driver whenever downstream clients attach or detach aliases.

## Risks
GPIO output direction calls `fpc202_gpio_set()` but ignores its return before programming direction. The LED child offset check uses `offset > FPC202_GPIO_COUNT`, which permits `offset == FPC202_GPIO_COUNT` even though valid GPIO offsets end at `FPC202_GPIO_COUNT - 1`. `fpc202_write_dev_addr()` updates the cache even if the AUX write fails after MOD write. LED mode register locking is separate from GPIO value paths, so LED-capable GPIO users and LED class operations must remain mutually exclusive through descriptor claiming.

## Test/Build Signals
Build requires I2C, I2C_ATR, GPIO, LEDS_CLASS, OF, and module support. Runtime signals include successful gpiochip registration with 28 lines, LED class devices for valid child offsets, ATR adapters for ports 0 and 1, correct alias translation on downstream I2C client probe/remove, and clean remove without LED blink callbacks after resources are released.
