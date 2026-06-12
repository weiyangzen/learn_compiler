# Research: sources/linux/arch/sparc/kernel/auxio_64.c

## Purpose
Implements the SPARC64 AUXIO platform driver, abstracting differences between SBUS and EBUS AUXIO devices.

## Important APIs/Data Structures
- Global exported `auxio_register` points at the mapped device register.
- Internal helpers `__auxio_rmw()` and `__auxio_set_bit()` perform synchronized register updates.
- Exported APIs `auxio_set_led()` and `auxio_set_lte()` provide board-control operations.
- `auxio_probe()` determines bus type, maps the register, and initializes LED state for EBUS devices.
- `auxio_init()` registers the platform driver with `fs_initcall` ordering.

## Control Flow
When OF platform matching finds an `auxio` node, `auxio_probe()` inspects the parent bus to choose SBUS or EBUS semantics, maps the register with the appropriate width, logs the device, and optionally enables the LED. Callers later use exported setters, which perform locked read-modify-write operations and normalize the differences between SBUS byte semantics and EBUS 32-bit semantics.

## Dependencies
Depends on OF/platform-driver infrastructure, IO accessors, and AUXIO bit definitions.

## Integration Points
Provides low-level board-control services to other SPARC64 code and must initialize before consumers like the floppy driver, which explains the `fs_initcall` ordering comment.

## Risks
Bus-type detection and masking rules are hardware-specific. The SBUS path clears `AUXIO_AUX1_MASK` bits on write, so callers depend on the helper preserving only valid state. Unknown parent buses cause probe failure.

## Test/Build Signals
Build signal is selection of `auxio_64.o` through the arch Makefile. Runtime signals are successful platform-driver registration/probe and exported LED/LTE control.
