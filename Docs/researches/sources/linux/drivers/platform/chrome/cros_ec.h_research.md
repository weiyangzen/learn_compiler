# Research: sources/linux/drivers/platform/chrome/cros_ec.h

## Purpose
This private header declares the ChromeOS EC core functions used by bus transport drivers in `drivers/platform/chrome/`.

## Important APIs/Data Structures
The header forward-declares `struct cros_ec_device` and `struct device`, includes interrupt types, and declares allocation, register/unregister, suspend/resume stage helpers, and `cros_ec_irq_thread()`.

## Control Flow
Transport drivers include this header, allocate a core EC object with `cros_ec_device_alloc()`, configure transport-specific callbacks and fields, call `cros_ec_register()`, and delegate PM and event handling to the declared helpers.

## Dependencies
It depends on `linux/interrupt.h` for `irqreturn_t`. Implementations live in `cros_ec.c`; callers must include the public Chrome EC platform data headers separately for `struct cros_ec_device` field definitions.

## Integration Points
The header connects bus transports such as I2C, ISHTP, and LPC to the core implementation without exposing these declarations globally outside the Chrome platform directory.

## Risks
Because this is a private header, adding new core lifecycle requirements requires updating every transport. The suspend/resume helpers are split into stages, so callers can misuse sequencing if they choose the wrong function.

## Test/Build Signals
Compile coverage comes from every Chrome EC transport object that includes this header. Link errors reveal mismatches between declarations and `cros_ec.c` exports.
