# Research: sources/linux/include/linux/gpio/forwarder.h

## Purpose
This header declares a GPIO forwarder abstraction that exposes selected existing GPIO descriptors through a new forwarded `gpio_chip`.

## Important APIs/Data Structures
`struct gpiochip_fwd` is opaque. Allocation is via `devm_gpiochip_fwd_alloc()`, mappings are added or removed with `gpiochip_fwd_desc_add()` and `gpiochip_fwd_desc_free()`, and the forwarded chip is published with `gpiochip_fwd_register()`. Accessor helpers return the backing `gpio_chip` and driver data. The remaining helpers forward request, direction, get, set, set-multiple, config, and IRQ conversion operations for an offset.

## Control Flow
A driver allocates a forwarder with a fixed number of GPIOs, associates each forwarded offset with a `gpio_desc`, registers the forwarder, and then gpiolib callbacks can delegate operations through the `gpiochip_fwd_gpio_*()` helpers.

## Dependencies
The header forward-declares GPIO descriptors/chips and a device pointer, relying on gpiolib and device-managed allocation implementations elsewhere.

## Integration Points
This is useful for composite drivers that need to present a virtual GPIO controller backed by descriptors obtained from another controller. It integrates with normal gpiolib provider callbacks by translating chip offsets back to descriptors.

## Risks
Offsets must be populated before use and freed consistently. Forwarded operations inherit sleepability, IRQ support, active-low behavior, and configuration limitations from the backing descriptors, so the virtual chip must advertise compatible capabilities.

## Test/Build Signals
Build coverage requires the forwarder implementation and gpiolib. Runtime signals include successful forwarder registration, forwarded multi-line get/set correctness, and expected `to_irq()` results for mapped and unmapped offsets.
