# Research: sources/linux/drivers/gpio/gpiolib-devres.c

## Purpose
This file provides device-managed GPIO consumer and chip-registration helpers. It wraps normal descriptor acquisition and chip registration in devres actions so resources are automatically released when the owning device detaches.

## Important APIs/Data Structures
Important exports include `devm_gpiod_get()`, `devm_gpiod_get_optional()`, `devm_gpiod_get_index()`, `devm_fwnode_gpiod_get_index()`, `devm_gpiod_get_index_optional()`, `devm_gpiod_get_array()`, `devm_gpiod_get_array_optional()`, `devm_gpiod_put()`, `devm_gpiod_unhinge()`, `devm_gpiod_put_array()`, and `devm_gpiochip_add_data_with_key()`. The local release callbacks call `gpiod_put()`, `gpiod_put_array()`, and `gpiochip_remove()`.

## Control Flow
Each managed getter first calls the unmanaged acquisition path, then registers a devres action with `devm_add_action_or_reset()`. If action registration fails, the reset path releases the resource immediately. Optional variants translate "not found" results to `NULL`. Array getters manage `struct gpio_descs` as one resource. `devm_gpiod_put()` and `devm_gpiod_put_array()` manually release registered actions, while `devm_gpiod_unhinge()` removes devres ownership without freeing the descriptor.

For GPIO providers, `devm_gpiochip_add_data_with_key()` registers a chip with lockdep keys and adds a devres action that removes the chip on device teardown.

## Dependencies
The file depends on device devres APIs, GPIO consumer descriptors, GPIO core internals from `gpiolib.h`, and `gpiochip_add_data_with_key()` provider registration.

## Integration Points
Consumer drivers use these APIs to bind GPIO lifetimes to their `struct device`. Provider drivers use `devm_gpiochip_add_data_with_key()` to avoid manual remove paths. Firmware-node-specific acquisition integrates through `gpiod_find_and_request()`.

## Risks
Nonexclusive GPIO descriptors can be acquired multiple times by the same device, so `devm_gpiod_get_index()` checks whether a release action is already registered before adding another. `devm_gpiod_unhinge()` is deprecated and can hide ownership problems if overused. Managed chip removal must happen in an order compatible with IRQ, sysfs, cdev, firmware, and consumer teardown.

## Test/Build Signals
Build signals are exported-symbol availability and compilation with GPIO consumer/provider APIs. Runtime tests should verify automatic cleanup on driver unbind, optional getters returning `NULL` for absent GPIOs, nonexclusive descriptors not double-released, explicit managed puts freeing resources once, and managed gpiochip removal unregistering provider state.
