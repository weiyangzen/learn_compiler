# Research: sources/linux/drivers/gpio/gpiolib-legacy.c

## Purpose
This file implements deprecated integer GPIO APIs on top of descriptor-based gpiolib. It preserves compatibility for older drivers while steering new code toward GPIO descriptors.

## Important APIs/Data Structures
Exports are `gpio_free()`, `gpio_request_one()`, `gpio_request()`, and `devm_gpio_request_one()`. These APIs use integer GPIO numbers, translate them to descriptors with `gpio_to_desc()`, and then call descriptor or legacy direction helpers.

## Control Flow
`gpio_request()` maps an integer GPIO to a descriptor and requests it, returning `-EPROBE_DEFER` if the integer appears valid but no descriptor exists yet. `gpio_request_one()` first requests the line and then configures input or output direction according to `GPIOF_*` flags; on direction failure it frees the line. `devm_gpio_request_one()` follows the same request/configure path and registers a devres action that calls `gpio_free()`.

## Dependencies
This file depends on legacy `<linux/gpio.h>` constants, GPIO descriptor conversion and request/free routines from gpiolib, device devres APIs, and GPIO direction helpers.

## Integration Points
It provides backward compatibility for drivers that still use global GPIO numbers. Managed legacy requests integrate with device teardown through `devm_add_action_or_reset()`.

## Risks
Integer GPIO numbers are less precise than descriptors and can obscure ownership, firmware mapping, and probe ordering. The compatibility behavior returning `-EPROBE_DEFER` for missing descriptors can mask invalid board data. New code should not add dependencies on this interface.

## Test/Build Signals
Build signals include successful export of the deprecated symbols. Runtime checks should cover request/free, input/output initial configuration, failure cleanup, and devm automatic release on unbind for legacy drivers.
