# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/gpio_service.h

## Purpose
Declares the private GPIO service structure and service-level lock/open/close functions.

## Important APIs/Data Structures
Defines `struct gpio_service` with `dc_context`, embedded `hw_translate`, embedded `hw_factory`, and `char *busyness[GPIO_ID_COUNT]`. Declares `dal_gpio_service_open`, `dal_gpio_service_close`, `dal_gpio_service_lock`, and `dal_gpio_service_unlock`.

## Control Flow
No executable flow; it describes state consumed by `gpio_service.c` and `gpio_base.c`.

## Dependencies
Forward declares `struct hw_translate` and `struct hw_factory`, though the struct embeds them by value and therefore requires complete definitions before use in compilation context.

## Integration Points
Included by GPIO base/service implementation files to share the service layout and private service operations.

## Risks
Embedding `hw_translate` and `hw_factory` by value makes include ordering important despite forward declarations.

## Test/Build Signals
Compilation of `gpio_service.c` and `gpio_base.c` validates that complete type definitions are available at include points.
