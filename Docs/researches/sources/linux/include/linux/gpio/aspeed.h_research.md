# Research: sources/linux/include/linux/gpio/aspeed.h

## Purpose
This header declares Aspeed GPIO cooperation hooks for a coprocessor or sideband owner that needs controlled access to GPIO registers. It allows shared GPIO access to be coordinated through request and release callbacks.

## Important APIs/Data Structures
The main structure is `struct aspeed_gpio_copro_ops`, with `request_access()` and `release_access()` callbacks. Public APIs are `aspeed_gpio_copro_grab_gpio()`, `aspeed_gpio_copro_release_gpio()`, and `aspeed_gpio_copro_set_ops()`.

## Control Flow
A coprocessor integration registers access callbacks with `aspeed_gpio_copro_set_ops()`. Callers can grab a GPIO descriptor and receive value-register offset, data-register offset, and bit number for coprocessor use. When done, they call `aspeed_gpio_copro_release_gpio()`.

## Dependencies
The header depends on kernel integer types and forward-declares `struct gpio_desc`. Implementations depend on the Aspeed GPIO driver and descriptor-based GPIO core.

## Integration Points
Aspeed platform code, GPIO driver code, and coprocessor firmware interfaces use these declarations to coordinate register-level GPIO ownership.

## Risks
Register offsets and bit positions expose hardware layout details, so stale descriptors or missing release calls can leave access ownership inconsistent. Callback implementations must serialize with the main GPIO driver to avoid concurrent register manipulation.

## Test/Build Signals
Build signals include Aspeed GPIO code linking these symbols. Runtime signals include successful ops registration, correct register offset/bit reporting for descriptors, access request/release pairing, and error returns for invalid descriptors.
