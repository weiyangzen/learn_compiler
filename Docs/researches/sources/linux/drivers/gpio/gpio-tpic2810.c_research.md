# Research: sources/linux/drivers/gpio/gpio-tpic2810.c

## Purpose
This I2C driver exposes the TI TPIC2810 8-bit LED driver as an output-only GPIO controller. It treats the LED output register as an 8-line GPIO output latch.

## Important APIs/Data Structures
`struct tpic2810` embeds a gpiochip, the I2C client, a cached output byte, and a mutex protecting write sequences. GPIO callbacks are output-only direction, get-direction, single set, and set-multiple.

## Control Flow
Probe allocates state, copies `template_chip`, assigns the parent, initializes the mutex, and registers the gpiochip. `tpic2810_set_mask_bits()` merges requested bits with the cached latch and writes the whole byte using SMBus command `TPIC2810_WS_COMMAND`. The cache is updated only after a successful I2C write.

## Dependencies
It depends on I2C/SMBus byte-data writes, gpiolib, OF/I2C matching, and sleepable GPIO semantics.

## Integration Points
The driver binds to `ti,tpic2810` or I2C ID `tpic2810`. Consumers see eight output-only GPIOs with `can_sleep = true`.

## Risks
There is no hardware readback; initial `buffer` starts at zero and may not match reset or bootloader-programmed output state. `set()` returns success even if the underlying I2C write fails because `tpic2810_set_mask_bits()` is `void`. Consumers cannot detect write errors through gpiolib set operations.

## Test/Build Signals
Build requires I2C and gpiolib. Runtime validation should verify all eight outputs, `set_multiple()` masks, I2C error injection behavior, and output-only direction rejection expectations from GPIO consumers.
