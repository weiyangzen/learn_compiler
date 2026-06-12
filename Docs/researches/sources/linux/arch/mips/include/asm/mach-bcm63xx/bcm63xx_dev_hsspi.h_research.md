# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_hsspi.h

## Purpose
This header exposes the registration hook for the BCM63xx high-speed SPI controller.

## Important APIs/Data Structures
The only API is `bcm63xx_hsspi_register()`.

## Control Flow
Platform setup code calls the register function when the active CPU variant has an HSSPI block and the board intends to expose it.

## Dependencies
The header includes `<linux/types.h>` but does not declare any types of its own. The real dependency is on implementation code and the register/address context from the BCM63xx CPU and IO layers.

## Integration Points
It integrates board setup with the HSSPI driver and is one of the per-device registration hooks coordinated by BCM63xx board code.

## Risks
The contract is intentionally minimal, so feature selection and platform capability checks must happen outside this header. Calling it on a CPU without HSSPI support would only be caught by implementation-time checks.

## Test/Build Signals
Build signals are limited to symbol resolution. Runtime validation is successful HSSPI device registration and probe on capable chips.
