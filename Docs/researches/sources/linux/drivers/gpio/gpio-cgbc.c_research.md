# Research: sources/linux/drivers/gpio/gpio-cgbc.c

## Purpose
GPIO driver for the Congatec Board Controller MFD. It exposes 14 GPIOs whose values and directions are controlled by controller commands rather than direct registers.

## Important APIs and Data Structures
`struct cgbc_gpio_data` stores the gpiochip, parent `cgbc_device_data`, and a mutex. The helper `cgbc_gpio_cmd()` wraps `cgbc_command()` with three command bytes and a one-byte response. Command IDs cover get, set, direction get, and direction set.

## Control Flow
Probe gets parent driver data, allocates state, initializes the mutex, fills the gpiochip, and registers it with `devm_gpiochip_add_data()`. Get and get-direction read the appropriate low or high group using `(offset > 7)`. Set performs read-modify-write under mutex. Direction-output first writes the output value, then switches direction to output.

## Dependencies
Depends on the CGBC MFD interface, platform device registration from the parent, GPIO core, and mutex serialization.

## Integration Points
Platform driver name and alias are `cgbc-gpio`. It integrates through `dev_get_drvdata(dev->parent)` and the parent command transport. GPIO operations can sleep indirectly through `cgbc_command()`, though the chip does not explicitly set `can_sleep`.

## Risks
Transport errors are returned directly to GPIO callers. Group selection is repeated in several paths and relies on modulo-8 bit addressing. Direction changes are serialized, but no local cache exists; all state comes from the controller. `can_sleep` omission is notable for a command-based backend.

## Test and Build Signals
Build requires `linux/mfd/cgbc.h`. Runtime validation should cover all 14 offsets, both command banks, mutex-protected set/direction operations, and error propagation from the controller command path.
