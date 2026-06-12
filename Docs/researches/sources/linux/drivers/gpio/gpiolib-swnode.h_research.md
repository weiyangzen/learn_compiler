# Research: sources/linux/drivers/gpio/gpiolib-swnode.h

## Purpose
This header declares the software-node GPIO lookup interface used by generic gpiolib firmware lookup code.

## Important APIs/Data Structures
It forward-declares `struct fwnode_handle` and `struct gpio_desc`, and declares `swnode_find_gpio()` plus `swnode_gpio_count()`.

## Control Flow
Callers pass a software-node firmware handle, connection id, index, and output flags pointer to `swnode_find_gpio()`. Count callers pass the firmware handle and connection id to `swnode_gpio_count()`. Implementations live in `gpiolib-swnode.c`.

## Dependencies
The header is intentionally small and depends only on forward declarations. Actual behavior depends on software-node property APIs and GPIO device lookup in the implementation.

## Integration Points
It connects generic GPIO lookup code with the software-node backend. The APIs mirror the OF and ACPI lookup/count shape so the firmware backends can be tried uniformly.

## Risks
There are no configuration stubs in this header, so build integration assumes `gpiolib-swnode.c` is available when these declarations are used. Callers must pass a valid software-node-backed fwnode or handle implementation errors.

## Test/Build Signals
Successful gpiolib builds and software-node GPIO consumer tests are the main signals. Lookup should return descriptors and native flags for valid software-node properties and `-ENOENT` for absent mappings.
