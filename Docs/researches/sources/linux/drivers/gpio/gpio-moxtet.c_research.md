# Research: sources/linux/drivers/gpio/gpio-moxtet.c

## Purpose
This Moxtet bus driver exposes GPIO lines on supported Turris Mox modules, currently the SFP module. It presents hard-wired input and output lines through gpiolib using Moxtet device read/write helpers.

## Important APIs/Data Structures
`struct moxtet_gpio_desc` defines input and output masks per module type. `struct moxtet_gpio_chip` stores the Moxtet device, gpiochip, and descriptor. The SFP descriptor marks GPIOs 0-2 as inputs and 4-5 as outputs within a 12-line namespace.

## Control Flow
`moxtet_gpio_probe()` checks the Moxtet module ID, allocates state, selects the descriptor, initializes the gpiochip callbacks, and registers it. `get_direction()` reports fixed input or output capability from the descriptor masks. Input `get` calls `moxtet_device_read()`, output `get` reads the last written state and shifts it into the output GPIO offset range. Output `set` reads the current written state, edits the output bit after subtracting the four input offset slots, and writes it back.

## Dependencies
The driver depends on the Moxtet bus API, Turris Mox module IDs, OF compatible `cznic,moxtet-gpio`, and gpiolib. GPIO operations can sleep because Moxtet device transactions may sleep.

## Integration Points
The Moxtet driver table binds `TURRIS_MOX_MODULE_SFP`. The gpiolib chip is a child of the Moxtet device and uses dynamic base. Unsupported module IDs return `-ENOTSUPP`.

## Risks
Only descriptor-marked pins are valid; other offsets return `-EINVAL`. Inputs cannot be configured as outputs and outputs cannot be configured as inputs, returning `-ENOTSUPP`. The output offset arithmetic assumes the hardware written-state byte packs outputs starting at zero while gpiolib exposes them after the four input slots.

## Test/Build Signals
Build with Moxtet bus and gpiolib support. Runtime validation requires a supported Turris Mox SFP module, successful gpiochip registration, correct fixed direction reporting, input reads through Moxtet, output writes through `moxtet_device_write()`, and error returns for unsupported offsets/directions.
