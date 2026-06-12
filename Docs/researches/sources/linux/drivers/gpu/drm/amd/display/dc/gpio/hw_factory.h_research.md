# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.h

## Purpose
Defines the generic GPIO hardware factory interface used by the GPIO service to instantiate and bind version-specific hardware pins.

## Important APIs/Data Structures
Defines `struct hw_factory` with `number_of_pins[GPIO_ID_COUNT]` and a nested `hw_factory_funcs` table for initializing/getting DDC, HPD, and generic pins and defining their register descriptors. Declares `dal_hw_factory_init`.

## Control Flow
No executable flow exists in the header, but the function table determines runtime dispatch in `gpio_service.c`.

## Dependencies
Forward declares hardware pin and GPIO object types. It relies on GPIO ID and DC version enums being visible to including translation units.

## Integration Points
Embedded in `struct gpio_service`, initialized by `hw_factory.c`, and consumed by `gpio_base.c` and `gpio_service.c`.

## Risks
Missing function-table entries can crash callers that assume a callback exists; older DCE factories omit generic descriptor callbacks despite nonzero generic counts.

## Test/Build Signals
Compilation validates consumers against the interface. Runtime opening of every advertised GPIO ID per factory validates callback completeness.
