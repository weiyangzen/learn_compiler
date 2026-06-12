# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/gpio_base.c

## Purpose
Implements the public GPIO object lifecycle and high-level pin operations: create, open, read/write, configure, lock/unlock, close, and destroy.

## Important APIs/Data Structures
Key APIs include `dal_gpio_create`, `dal_gpio_open_ex`, `dal_gpio_get_value`, `dal_gpio_set_value`, `dal_gpio_set_config`, `dal_gpio_get_pin_info`, `dal_gpio_get_sync_source`, and `dal_gpio_destroy`. It uses `struct gpio`, `struct gpio_service`, and the hardware container union for DDC/HPD/generic objects.

## Control Flow
Creation allocates a `gpio`, initializes its identity, and dispatches to factory init callbacks based on ID. Open delegates to `dal_gpio_service_open`, which binds concrete pins. Operations forward to `gpio->pin->funcs`. Destroy frees the hardware container matching the GPIO ID and then the GPIO object.

## Dependencies
Depends on GPIO interface headers, service interface, `hw_gpio.h`, `hw_translate.h`, `hw_factory.h`, and `gpio_service.h`.

## Integration Points
This is the object facade used by DDC, HPD IRQ, and generic mux service APIs. It bridges public DAL GPIO handles to the factory-created hardware pin implementations.

## Risks
`dal_gpio_open_ex` checks only `gpio->hw_container.ddc` for allocation failure, even for non-DDC IDs due to the union layout. Sync and GSL are noted as TODO and do not allocate hardware containers.

## Test/Build Signals
Runtime validation should cover create/open/close/destroy for DDC data/clock, HPD, and generic pins, plus error paths for already-open and null-pin operations.
