# Research: sources/linux/drivers/gpio/gpiolib-swnode.c

## Purpose
This file implements GPIO lookup and counting for software nodes. It lets platform code describe GPIO references with software-node properties and maps those references to GPIO devices by firmware node or, as a compatibility fallback, by GPIO chip label.

## Important APIs/Data Structures
Public functions are `swnode_find_gpio()` and `swnode_gpio_count()`. With `CONFIG_GPIO_SWNODE_UNDEFINED`, it also exports `swnode_gpio_undefined`, a special software node used to represent intentionally undefined GPIOs such as internal SPI chip selects.

The lookup format expects each software-node GPIO reference to provide two arguments: GPIO number and native GPIO lookup flags.

## Control Flow
`swnode_find_gpio()` validates that the consumer firmware node is a software node, iterates standard GPIO property names, and uses `fwnode_property_get_reference_args()` to fetch a two-argument reference. `-ENOTCONN` is translated to `-EPROBE_DEFER` because the referenced software node may exist but not yet be registered. It then resolves the provider with `swnode_get_gpio_device()`, gets the descriptor by offset, and returns native flags from the second argument.

`swnode_gpio_count()` tries the same property-name sequence and counts references by repeatedly fetching indexed entries until lookup fails.

## Dependencies
The file depends on software-node/fwnode property APIs, GPIO device lookup by fwnode or label, GPIO property constants, and optional registration of `swnode_gpio_undefined`.

## Integration Points
It is used by the generic firmware-node GPIO lookup path for software-node backed devices. SPI and board-description code can use the undefined node sentinel to represent holes in GPIO arrays.

## Risks
The label fallback is explicitly a compatibility workaround for consumers that create detached dummy software nodes; it can produce ambiguous matches if labels are reused. Descriptor lifetime has a noted FIXME because the GPIO device reference is dropped while returning a descriptor. The two-argument native-flags contract must be followed by all software-node GPIO properties.

## Test/Build Signals
Builds should cover `CONFIG_GPIO_SWNODE_UNDEFINED` enabled and disabled. Runtime tests should verify software-node GPIO lookup, probe deferral on unregistered referenced nodes, undefined-node handling returning `-ENOENT`, count behavior for multiple references, and label fallback compatibility.
